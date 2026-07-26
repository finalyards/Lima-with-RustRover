# Lima trial

Evaluating the usefulness of [Linux Machines](https://github.com/lima-vm/lima) as the development platform.

## Aim

A sandboxed, VM development environment for:

- web applications
- embedded Rust
- Docker Compose -anything


The focus is on *remote development*, i.e. the RustRover IDE's remote agent will run within the VM. 

>This should provide added sandboxing benefits, since the source (and tools used for building it) never steps ground on the host's file system.

Apple Silicon host only

- VM is ARM by default, but we may do performance tests between that and x86 (via Rosetta)

<!--
`Virtualization.framework`

- just because (no QEMU install)
- Rosetta needs it
-->


## Requirements

- An Apple Silicon Mac
- Rust Rover IDE (or similar) installed (optional)

<!--
Author uses:
- macOS 27 Beta 2
- Lima 2.1.3
-->

## Installation

>If you use Homebrew, see install options on Lima web site.


### Download and install

1. Download the latest from the [Lima Releases]([https://github.com](https://github.com/lima-vm/lima/releases)) (`lima-2.1.3-Darwin-arm64.tar.gz`).


2. Extract to `~/.local/lima`

	```
	% mkdir -p ~/.local/lima
	% tar -xzf lima-2.1.3-Darwin-arm64.tar.gz -C ~/.local/lima
	```

	Bring them out of quarantine (i.e. you trust the source):

	```
	% sudo xattr -r -d com.apple.quarantine ~/.local/lima
	```
	
3. Make sure `~/bin` exists, is on your `PATH`, and make symbolic links.

	```
	% cd ~/bin
	% ln -sf ~/.local/lima/bin/lima .
	% ln -sf ~/.local/lima/bin/limactl .
	```

4. Test access:

	```
	% limactl --version
	limactl version 2.1.3
	```


### Command completion

>Covered only for `zsh`.

```
# Create a local completion directory if it doesn't exist
mkdir -p ~/.zsh/completion

# Generate the completion script
limactl completion zsh > ~/.zsh/completion/_limactl

# Add these lines to your ~/.zshrc if they are not already present:
# fpath=(~/.zsh/completion \$fpath)
# autoload -Uz compinit && compinit
```

Now, when you..

```
% limactl {tab}
```

..you should see:



## Using

### Plain test

```
% limactl start --name=abc template://default
```

```
👉
WARN[0000] Template locator "template://default" should be written "template:default" since Lima v2.0 
? Creating an instance `abc` Proceed with the current configuration
INFO[0006] Starting the instance "abc" with internal VM driver "vz" 
INFO[0006] Attempting to download the image              arch=aarch64 digest="sha256:5e091e27d60116efbb0c743b8dd5cb2d15618e414ef04db0817ed43c8e2d7c7b" location="https://cloud-images.ubuntu.com/releases/resolute/release-20260520/ubuntu-26.04-server-cloudimg-arm64.img"
Downloading the image (ubuntu-26.04-server-cloudimg-arm64.img)
349.16 MiB / 895.26 MiB [------------->_____________________] 39.00% 33.48 MiB/s
```

..until

```
INFO[0077] READY. Run `limactl shell abc` to open the shell. 
```

```
% lima --instance=abc uname -a
Linux lima-abc 7.0.0-15-generic #15-Ubuntu SMP PREEMPT_DYNAMIC Wed Apr 22 15:54:12 UTC 2026 aarch64 GNU/Linux
```

You can now play with the Linux instance. 

>Since we installed the command completion, use `limactl {tab}` to see the commands!

⏲️⏲️..

Once done, you can:

```
% limactl delete --force abc
```

---

Before we make real tests, let's sandbox the VM so it cannot reach the host filesystem.

## Sandboxing

<!-- Is this needed???
Create an ssh key pair:

```
% ssh-keygen -t ed25519 -f ~/.ssh/lima_sandbox_id -N ""
```

>We want to generate such a dedicated key, for remote development authentication purposes.
-->

There is a VM specification file `plain.yaml`. 

Let's launch it:

```
% limactl start --mount-none --name def plain.yaml
```

That shares the current working folder, but nothing else. 

>Hint: Instead of not sharing anything, you might want to `--mount-only ~/VM` (or something similar) - a singular folder for exchanging files with the VM.

```
% lc shell def
```

### IDE Remote development

<!--r
You can use any of the public SSH keys with `~/.ssh` for reaching the VM.

Let's pick one: `~/.ssh/id_ed25519.pub`
-->

#### 1. Set up a passwordless connection (ssh)

---

NOTE!

If we were using Homebrew, there would be `~/.lima/{...}/ssh.config` files, which could be used for tying Rust Rover IDE to Lima VMs.

Such files seem rather... defaulty, since the plain `limactl` says this:

```
WARN[0000] `limactl show-ssh` is deprecated. Instead, use `ssh -F /Users/asko/.lima/def/ssh.config lima-def`. 
```

So - is there a way to create one?

---

```
% limactl show-ssh --format=config def >> ~/.ssh/config
```

That command adds the *currently running* VM setup to your `~/.ssh/config` -file.

You might want to see the contents first. In 2.1.3, it instructs (RustRover IDE) to forward ssh traffic to a `.sock`, passing between the domains without need for TCP/IP.

>Hint! If working more like this, perhaps you want to create `~/.ssh/lima-{name}` instead, and `Include` those from the `~/.ssh/config`? *tbd.*


With the change, this should work:

```
% ssh lima-def -- uname -a
Linux lima-def 7.0.0-22-generic #22-Ubuntu SMP PREEMPT_DYNAMIC Mon May 25 15:37:49 UTC 2026 aarch64 GNU/Linux
```


#### 2. Set up Rust Rover IDE

- `File` > `Remote Development...`
	- `SSH Connection` > `New Connection` (button)
	- press the gear icon

	![](.images/remote-dialog.png)
	
	Set the values as shown; press `Test Connection`.

  ![](.images/remote-success.png)


- Use the connection

	![](.images/remote-install.png)
	
	The "Project directory" is a folder within the VM. Go create one (`ssh lima-def`) unless you already have it.
	
	![](.images/remote-progress.png)
	
	The install takes 1..3 minutes. 
	
	You'll have binaries installed in the VM that allow *all code to exist only within the sandboxed environment*.
	
---

Once done, open the Terminal and there should be no doubt that you are `Remote`:

![](.images/remote-terminal.png)

>Note: The application thus opening is `RustRover (EAP)` (Early Access Program), at least as of Jun'26.


You can now set up this VM Linux instance the way you like. 

>To make real work, adjust the YAML file to pre-install your toolchains.


## Advanced

### Native ARM64 VM + Rosetta `binfmt`

Seems `aarch64` architecture is kicking fine on the VM.

If you ever need to run `x86_64` Linux, enable these in the config:

```
vmOpts:
  vz:
    rosetta:
    enabled: true
    binfmt: true
```

That's all you'll really need for it!  The architecture of the VM is still `aarch64`, but it's able to execute x86_64 binaries.

<!-- hidden
Test within the VM:

```
$ ls -l /proc/sys/fs/binfmt_misc/rosetta
-rw-r--r-- 1 root root 0 Jun 26 20:25 /proc/sys/fs/binfmt_misc/rosetta
```
-->

## Additional: Docker & Docker Compose

```
% limactl start --mount-none --name klm docker.yaml
```

>Was unable to set the `docker` group to the user in `docker.yaml` (`#help` please fix?!).  Do this:
>
>```
>$ sudo usermod -aG docker $USER
>$ newgrp docker
>```

Within the VM <sub>`limactl chell klm`</sub>:

```
$ docker run hello-world
...
Hello from Docker!
...
```

Testing Docker Compose:

```
$ echo -e "services:\n  web:\n    image: nginx:alpine\n    ports:\n      - '8080:80'\n  ping:\n    image: alpine\n    command: ping web" | docker compose -f - up -d
```

```
[+] up 18/18
 ✔ Image alpine               Pulled                                                                                                    3.9s
 ✔ Image nginx:alpine         Pulled                                                                                                    4.7s
 ✔ Network askoguest_default  Created                                                                                                   0.0s
 ✔ Container askoguest-web-1  Started                                                                                                   0.2s
 ✔ Container askoguest-ping-1 Started  ```
```

That's pretty much it!


## Using in your projects

The author aims to have a:

```
.lima/
	prep.yaml
```

The first project to support this can be seen [here](https://github.com/finalyards/Den-cloud-left/blob/main/.lima/project.templ.yaml).

I needed to do some tweaks:

- handling mount from a `Makefile` since the YAML does not allow `--mount-only` (excluding base mounts).
- templating with `{PWD}` and `{DIR_NAME}` - though that is now *not used* because of the `--mount-only` issue above.
- `mountInotify` seems good
- `ssh.localPort: 49922` instead of `ssh.loadDotSSHPubKeys` is more explicit (thus better).

And make some compromises:

- the shared project folder is visible as both `/Users/{yourid}/.../X` and `/home/lima/X`. The first one is not used.

All in all, the setup works, and helps me develop:

- with having reproducible playgrounds
- without installing *any* tools (except for Lima and the IDE) on the host

This repo now **gets archived**. Hope it helps you!
