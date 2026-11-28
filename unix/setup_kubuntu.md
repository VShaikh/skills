# setup profile
```
ln -s ~/git/skills/unix/scripts ~/scripts
mkdir -p /home/vahid/.config/pip/
touch /home/vahid/.config/pip/pip.conf
cd scripts
./setup_profile.sh
```

# install basic packages
```
sudo apt update
sudo apt install gedit
sudo apt install git
```
# install jdk
```
sudo apt install openjdk-21-jdk
```
# create ssh key
```
ssh-keygen -t rsa
```
# clone git repos
```
git config --global user.name "Vahid Shaikh"
git config --global user.email "meet2vah1d@gmail.com"

mkdir /home/vahid/git
cd /home/vahid/git
git clone git@github.com:VShaikh/skills.git
git clone git@github.com:VShaikh/flutter_utils.git
git clone git@github.com:VShaikh/flu_console.git
git clone git@gitlab.com:vs-utils/coding-practice.git
git clone git@gitlab.com:mytube/mytube-web-fastapi-solr.git
git clone git@gitlab.com:mytube/mytube-app-flutter-python
git clone git@gitlab.com:mytube/mytube-web-python
git clone git@gitlab.com:mytube/mytube-web-zio
git clone git@gitlab.com:mytube/mytube-app-flutter-zio
git clone git@gitlab.com:mytube/mytube-app-flutter-zio-hig
git clone git@gitlab.com:vs-utils/utils-python.git
git clone git@gitlab.com:vs-utils/opencv-utils-python.git
git clone git@gitlab.com:vs-utils/sbt-common-tasks.git
git clone git@gitlab.com:vs-utils/media-utils-scala.git
git clone git@gitlab.com:vs-utils/common-utils-python.git
git clone git@gitlab.com:vs-utils/media-utils-python.git
git clone git@gitlab.com:vs-utils/machine-learning-python.git
```
# insall android studio
```
rm -fr android-studio
tar -xvzf android-studio-2025.2.1.8-linux.tar.gz
sudo mv android-studio /opt/
sudo chmod 755 /opt/android-studio -R
sudo chown vahid:vahid /opt/android-studio -R
/opt/android-studio/bin/studio

```
# install flutter
```
sudo apt-get update -y && sudo apt-get upgrade -y
sudo apt-get install -y curl git unzip xz-utils zip libglu1-mesa
sudo apt-get install -y clang cmake ninja-build libgtk-3-dev mesa-utils
sudo apt install mesa-utils-extra

tar -xvf flutter_linux_3.38.2-stable.tar.xz
sudo mv flutter /opt/
sudo chmod 755 /opt/flutter -R
sudo chown vahid:vahid /opt/flutter -R

#flutter doctor --android-licenses
yes | ~/Android/Sdk/cmdline-tools/latest/bin/android sdk --accept-licenses
flutter doctor

cd $(dirname $(dirname $(which flutter)))
git fetch --tags
git checkout 3.38.2

dart pub global activate fvm
fvm install 3.38.2
fvm use 3.38.2
```
# install IntelliJ Idea
```
tar -xvzf ideaIC-2025.2.4.tar.gz
sudo mv idea-IC-252.27397.103 /opt/
sudo ln -s /opt/idea-IC-252.27397.103 /opt/idea
sudo chmod 755 /opt/idea -R
sudo chown vahid:vahid /opt/idea -R
/opt/idea/bin/idea
```
# install sublime
```
sudo dpkg -i sublime-text_build-4200_amd64.deb
```
# install postman
```
tar -xvzf postman-linux-x64.tar.gz
sudo mv Postman /opt/
sudo chmod 755 /opt/Postman -R
sudo chown vahid:vahid /opt/Postman -R

wget -D /opt/Postman/icon.png https://www.svgrepo.com/show/354202/postman-icon.svg
mv /opt/Postman/postman-icon.svg /opt/Postman/icon.png

cat <<EOF > /tmp/postman.desktop
[Desktop Entry]
Version=1.0
Name=Postman
Comment=Postman Desktop
Exec=/opt/Postman/Postman
Path=/opt/Postman/
Icon=/opt/Postman/icon.png
Terminal=false
Type=Application

EOF

sudo mv /tmp/postman.desktop /usr/share/applications/
```
# install solr
```
tar -xvzf solr-9.9.0.tgz
sudo mv solr-9.9.0 /opt/
sudo ln -s /opt/solr-9.9.0 /opt/solr
sudo chmod 755 /opt/solr-9.9.0 -R
sudo chown vahid:vahid /opt/solr-9.9.0 -R
```
# install pycharm
```
tar -xvzf pycharm-2026.3.0.2.tar.gz
sudo mv pycharm-2026.3.0.2 /opt/
sudo ln -s /opt/pycharm-2026.3.0.2 /opt/pycharm
sudo chmod 755 /opt/pycharm/ -R
sudo chown vahid:vahid /opt/pycharm/ -R
/opt/pycharm/bin/pycharm
```

# install antigravity
```
tar -xvf Antigravity.tar.gz
sudo mv Antigravity-x64 /opt/
sudo ln -s /opt/Antigravity-x64 /opt/antigravity
sudo chmod 755 /opt/antigravity/ -R
sudo chown vahid:vahid /opt/antigravity/ -R
/opt/antigravity/antigravity
```


# miniconda
```
./Miniconda3-latest-Linux-x86_64.sh
conda
conda tos accept
```

# go language
```
tar -xvf go1.27.4.linux-amd64.tar.gz
sudo mv go /opt/
sudo chmod 755 /opt/go -R
sudo chown vahid:vahid /opt/go -R

```

## create systemd / systemctl service for pypi
```shell
gedit /home/vahid/.config/pip/pip.conf
conda
conda create -n pypi python=3.12.0 -y
conda activate pypi
python -m pip install --upgrade pip
python -m pip install pypiserver
mkdir -p /home/vahid/.pypi_packages
```
```shell
sudo gedit /etc/systemd/system/pypi.service

[Unit]
Description=Process for PyPi Server
After=network.target

[Service]
User=vahid
Group=vahid
WorkingDirectory=/home/vahid/miniconda3/envs/pypi/bin/
ExecStart=/home/vahid/miniconda3/envs/pypi/bin/pypi-server run -p 8090 ~/.pypi_packages/

[Install]
WantedBy=multi-user.target

sudo systemctl daemon-reload
sudo systemctl enable pypi.service

srestart pypi
```
