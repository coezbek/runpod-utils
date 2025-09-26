README.txt
# My Runpod Utils

To be able to quickly connect and get started on a new Runpod.

```
runpod-set <ssh command from runpod console> # will set port/host/user for all the following commands
runpod-ssh                                   # ssh into the runpod and cd to /workspace
runpod-sync                                  # sync all git-tracked files to /workspace
```

## Prerequisites

You already are able to manually ssh into your Runpod instance.

## One-time setup

1. Update `/.ssh/config` to create `runpod` host alias:

```bash
Include ~/.ssh/runpod.conf

Host runpod
  User root
  IdentityFile ~/.ssh/id_rsa # or your key file
  ServerAliveInterval 30
  ServerAliveCountMax 3
```

2. Update `~/.bashrc`

```bash
# Parse an ssh command and update ~/.ssh/runpod.conf
runpod-set() {
  local args=("$@")
  [[ ${args[0]} == ssh ]] && args=("${args[@]:1}")

  local user="" host="" port=""
  for ((i=0; i<${#args[@]}; i++)); do
    arg="${args[i]}"
    case "$arg" in
      -p)   port="${args[i+1]}"; ((i++));;
      -p*)  port="${arg#-p}";;
      -l)   user="${args[i+1]}"; ((i++));;
      -l*)  user="${arg#-l}";;
      -* )  ;;                         # ignore other flags (-i, -o, etc.)
      *@* ) user="${arg%@*}"; host="${arg#*@}";;
      *   )
        [[ -z "$host" ]] && host="$arg"   # bare host/IP
        ;;
    esac
  done

  : "${host:?Usage: runpod-set ssh user@host -p <port> [other flags...]}"
  : "${port:=22}"
  : "${user:=root}"

  mkdir -p ~/.ssh
  {
    echo "Host runpod"
    echo "  HostName ${host}"
    echo "  Port ${port}"
    echo "  User ${user}"
  } > ~/.ssh/runpod.conf
  chmod 600 ~/.ssh/runpod.conf
  echo "Updated runpod -> ${user}@${host}:${port}"

  echo "Ensuring rsync is installed on ${user}@${host}..."
  ssh runpod "DEBIAN_FRONTEND=noninteractive apt-get -qq update && apt-get -qq install -y rsync python3-pyaudio ffmpeg libasound-dev portaudio19-dev git-lfs && pip install uv && uv tool update-shell && mkdir -p /workspace && cd /workspace && uv venv && uv pip install huggingface_hub[cli] torch " \
    && echo "Installed on pod: rsync, pip" \
    || echo "Warning: apt commands failed (maybe not Debian/Ubuntu?)."
}

# Quality-of-life helpers

# SSH into runpod, cd to /workspace, and start an interactive shell
runpod-ssh() {
  if [ $# -eq 0 ]; then
    ssh -t runpod "cd /workspace && exec \$SHELL -l"
  else
    ssh runpod "$@"
  fi
}

# Sync all Git-tracked files to the runpod workspace (default /workspace)
runpod-sync() {
  local dest="${1:-/workspace/}"
  local ssh_cmd='ssh -T'   # no TTY for rsync

  # Ensure destination exists
  $ssh_cmd runpod "mkdir -p \"$dest\""

  # Sync files unless those ignored by Git (but include force-added with -f)
  git ls-files -zco --exclude-standard \
  | rsync -0avz --human-readable \
      --files-from=- --exclude='.git' \
      --no-i-r --info=progress2 --info=name0 \
      -e "$ssh_cmd" ./ runpod:"$dest"
}
```

On change reload using:
```
source ~/.bashrc
```

