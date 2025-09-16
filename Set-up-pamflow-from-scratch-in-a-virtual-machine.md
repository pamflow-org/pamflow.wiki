# Ubuntu server
## Set rsa-keys
RSA-keys simplifies access to the virtual machine (VM)

On local machine check if keys already exist. check if id_ed25519 and id_ed25519.pub exist
```bash
ls -l ~/.ssh
```

If they do not exist, create them with
```bash
ssh-keygen
```

Copy the keys to the server
```bash
ssh-copy-id -p [port_number] [user@hostname]
```

## Install Git
```bash
git --version  # Check if already installed; if not, install it
sudo apt install git -y
git --version
```

## Install miniconda
Download latest installer
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

Install
```bash
bash Miniconda3-latest-Linux-x86_64.sh
```

Activate miniconda
```bash
source ~/.bashrc
```

Verify installation
```bash
conda --version
```

Remove installer
```bash
rm Miniconda3-latest-Linux-x86_64.sh
```

## Set up environment
Check instructions on the [documentation webpage](https://pamflow.readthedocs.io/en/latest/tutorial/setup.html)