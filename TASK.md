# BYOS (Bring Your Own Server) / Local Deployment Implementation

## Overview
Modify the ClawControl CLI to support deploying OpenClaw directly to the current machine (localhost) without requiring cloud VPS provisioning. This is for users who SSH into their own infrastructure (GCP, AWS, bare metal) and want to install OpenClaw locally.

## PRD Requirements

### Current Problem
Users who SSH into their own GCP instance and run `clawcontrol /new` are forced to select cloud provider templates. Even with "Blank configuration," the wizard assumes remote deployment and forces dummy API key input.

### Target Solution
Add a **"Current Machine (Local / BYOS)"** template option that:
1. Skips cloud API key prompts entirely
2. Skips SSH key generation (uses local user's SSH)
3. Detects current user (e.g., `gcpuser`) instead of hardcoding `root`
4. Sets workspace path to `/home/$USER/.openclaw` instead of `/root`
5. Performs pre-flight dependency checks (unzip, curl, build-essential)
6. Auto-installs missing dependencies
7. Installs OpenClaw directly on the current machine

## Files to Modify

### 1. `src/types/index.ts`
**Changes:**
- Add `"byos"` to `Provider` type: `type Provider = "hetzner" | "digitalocean" | "vultr" | "byos";`
- Add `"byos"` to `ProviderSchema` enum
- Create `BYOSConfigSchema` with optional fields (no API key needed)
- Update `DeploymentConfigSchema` to make provider configs optional for BYOS

### 2. `src/providers/index.ts`
**Changes:**
- Add `"byos"` to `SUPPORTED_PROVIDERS` array
- Add entry to `PROVIDER_NAMES`: `byos: "Current Machine (Local)"`

### 3. `src/services/deployment.ts`
**Major Changes:**

#### Modify `createServer()` method:
```typescript
private async createServer(): Promise<void> {
  const config = this.deployment.config;

  if (config.provider === "byos") {
    await this.setupLocalDeployment();
  } else if (config.provider === "hetzner") {
    await this.createHetznerServer();
  } else if (config.provider === "digitalocean") {
    await this.createDigitalOceanServer();
  } else {
    throw new Error(`Unsupported provider: ${config.provider}`);
  }
}
```

#### Add `setupLocalDeployment()` method:
- Set `serverIp` to `"127.0.0.1"`
- Detect current user: `process.env.USER || os.userInfo().username`
- No SSH key generation needed
- Store username in deployment state for later use

#### Modify `uploadSSHKey()`:
- Skip entirely for BYOS (no cloud API to upload to)

#### Modify `connectSSH()`:
- For BYOS: Connect to `127.0.0.1` as current user
- Load SSH key from `~/.ssh/id_ed25519`
- Handle permission errors gracefully

#### Modify checkpoint order for BYOS:
- Skip `server_created` and `ssh_key_uploaded` checkpoints
- Start directly from `ssh_connected`

### 4. `src/services/ssh.ts`
**Changes:**
- Add `loadSystemSSHKey()` function to load user's default SSH key
- Modify `createSSHConnection()` signature to accept optional username
- Add support for connecting as non-root user

```typescript
export function loadSystemSSHKey(): SSHKeyPair | null {
  const sshDir = join(homedir(), ".ssh");
  const privateKeyPath = join(sshDir, "id_ed25519");
  const publicKeyPath = join(sshDir, "id_ed25519.pub");
  
  if (!existsSync(privateKeyPath)) {
    return null;
  }
  
  return {
    privateKey: readFileSync(privateKeyPath, "utf-8"),
    publicKey: existsSync(publicKeyPath) ? readFileSync(publicKeyPath, "utf-8") : "",
  };
}
```

### 5. `src/services/setup/index.ts`
**Major Changes:**

#### Add dependency check functions:
```typescript
export async function checkDependencies(ssh: SSHConnection): Promise<string[]> {
  const missing: string[] = [];
  const deps = ["curl", "wget", "git", "build-essential", "unzip"];
  
  for (const dep of deps) {
    const result = await ssh.exec(`which ${dep}`);
    if (result.code !== 0) {
      missing.push(dep);
    }
  }
  
  return missing;
}

export async function installDependencies(ssh: SSHConnection, deps: string[]): Promise<void> {
  const aptEnv = "DEBIAN_FRONTEND=noninteractive";
  await execOrFail(
    ssh,
    `${aptEnv} apt-get update && ${aptEnv} apt-get install -y ${deps.join(" ")}`,
    "Failed to install dependencies"
  );
}
```

#### Modify `configureOpenClaw()`:
- Use detected username for workspace path
- Set workspace to `/home/${username}/.openclaw/workspace` instead of `/root/...`

#### Modify systemd service installation:
- Use detected username instead of hardcoded `root`
- Adjust `WorkingDirectory` and `HOME` environment variable

### 6. `src/components/NewDeployment.tsx`
**Major Changes:**

#### Add BYOS to template choices:
```typescript
const choices: Array<{ label: string; template: Template | null }> = [
  { label: "Current Machine (Local / BYOS)", template: BYOS_TEMPLATE },
  { label: "Blank configuration (Remote VPS)", template: null },
  ...templates.map((tmpl) => ({
    label: `${tmpl.name} ${tmpl.builtIn ? "[built-in]" : "[custom]"}`,
    template: tmpl,
  })),
];
```

#### Create BYOS template:
```typescript
const BYOS_TEMPLATE: Template = {
  id: "__byos__",
  name: "Current Machine (Local / BYOS)",
  description: "Deploy OpenClaw directly to this machine",
  builtIn: true,
  createdAt: new Date().toISOString(),
  provider: "byos",
  aiProvider: "",
  model: "",
  channel: "telegram",
};
```

#### Modify step list for BYOS:
- When BYOS template selected, skip: `api_key_choose`, `droplet_size`
- Go directly to: `ai_provider`, `ai_api_key_choose`, etc.

#### Update progress calculation:
- Adjust step numbers for BYOS flow (fewer steps)

### 7. `src/services/config.ts`
**Changes:**
- Ensure `serverId` and `sshKeyId` can be undefined in state
- Add `username` field to `DeploymentState` for BYOS deployments

## Key Implementation Details

### User Detection
```typescript
import { userInfo } from "os";

function getCurrentUser(): string {
  return process.env.USER || userInfo().username || "root";
}
```

### Workspace Path Calculation
```typescript
function getWorkspacePath(username: string): string {
  if (username === "root") {
    return "/root/.openclaw/workspace";
  }
  return `/home/${username}/.openclaw/workspace`;
}
```

### BYOS Deployment State
```typescript
// Initial state for BYOS
{
  status: "initialized",
  serverIp: "127.0.0.1",
  username: "gcpuser",  // detected current user
  serverId: undefined,
  sshKeyId: undefined,
  checkpoints: [],
}
```

### Checkpoint Order for BYOS
```typescript
const BYOS_CHECKPOINT_ORDER: CheckpointName[] = [
  // "server_created",     // SKIPPED
  // "ssh_key_uploaded",   // SKIPPED
  "ssh_connected",
  "swap_configured",
  "system_updated",
  "dependencies_installed",  // NEW: Check/install deps
  "nvm_installed",
  "node_installed",
  "pnpm_installed",
  "chrome_installed",
  "openclaw_installed",
  "openclaw_configured",
  "tailscale_installed",
  "tailscale_authenticated",
  "tailscale_configured",
  "daemon_started",
  "completed",
];
```

## UI Flow for BYOS

### /new Command
1. **Template Choice**: Show "Current Machine (Local / BYOS)" as first option
2. **Name**: Standard deployment name input
3. **AI Provider**: Select AI provider (Anthropic, OpenAI, etc.)
4. **AI API Key**: Enter AI provider API key
5. **Model**: Enter model identifier
6. **Telegram Token**: Enter Telegram bot token
7. **Telegram User**: Enter allowed Telegram user ID
8. **Tailscale**: Choose to configure Tailscale or skip
9. **Confirm**: Review configuration
10. **Complete**: Deployment config saved

### /deploy Command
1. **Detect Environment**: Show OS detection (Ubuntu 22.04 LTS found)
2. **Check Dependencies**: Check for curl, wget, git, build-essential, unzip
3. **Install Dependencies**: Auto-install any missing packages
4. **Connect SSH**: Connect to 127.0.0.1 as current user
5. **Setup Swap**: Configure 4GB swap
6. **Update System**: Run apt update/upgrade
7. **Install NVM**: Install Node Version Manager
8. **Install Node.js**: Install LTS Node.js
9. **Install pnpm**: Install pnpm package manager
10. **Install Chrome**: Install Google Chrome
11. **Install OpenClaw**: Install OpenClaw globally
12. **Configure OpenClaw**: Write config with proper paths
13. **Install Tailscale**: Install Tailscale (optional)
14. **Start Daemon**: Install and start systemd service

## Testing Checklist

- [ ] BYOS option appears in template list
- [ ] API key prompts skipped for BYOS
- [ ] Current user detected correctly
- [ ] SSH connects to 127.0.0.1
- [ ] Dependencies checked and auto-installed
- [ ] OpenClaw installed in correct user directory
- [ ] Systemd service created with correct user
- [ ] Idempotent (re-running /deploy works)

## Notes

- BYOS assumes the user has sudo privileges for dependency installation
- SSH key at `~/.ssh/id_ed25519` must exist and be configured for localhost
- For GCP instances, user is typically `gcpuser` with sudo access
- Workspace paths must be writable by the detected user
