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

## Install ffmpeg -- To be clarified
BirdNET requires the librosa python packge, which requires ffmpeg to read audio data.
Verify it ffmpeg is installed
```bash
ffmpeh -h
```

If not, install
```bash
sudo apt-get install ffmpeg
```
note: no sure why I get errors like: "Error processing the 225th: files Generic audio read error occurred from librosa." when running species detection node.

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
Check instructions on the [documentation webpage](https://pamflow.readthedocs.io/en/latest/beginner_tutorial/setup.html#)

# Test using tutorial sample data

Get the data. Check that the download link is for the latest version of the [data in Zenodo](https://zenodo.org/records/17208865)
```bash
wget "https://zenodo.org/records/17208865/files/pamflow_tutorial_data.zip?download=1"
```

Unzip content
```bash
unzip pamflow_tutorial_data.zip -d <target_dir>
```

Copy  `field_deployments_sheet.xlsx` and `target_species.csv` to input directory
```bash
cp field_deployments_sheet.xlsx ~/pamflow/input/field_deployments/field_deployments_sheet.xlsx
cp target_species.csv ~/pamflow/input/target_species/target_species.csv
```

Set audio_root_directory
```bash
cd ~/pamflow
mkdir -p conf/local && echo "audio_root_directory: ../pamflow_tutorial_data/sample_audios/" > conf/local/parameters.yml
```

Run pamflow's pipelines (link to [documentation](https://pamflow.readthedocs.io/en/latest/documentation/index.html))

