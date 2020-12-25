
# Compiling from source

* Install nodejs and npm. Recommended version is 12.18 , just because that's the version where dizqueTV is being tested. Higher versions may work but not tested. Installing a specific nodejs version in your raspberry PI (or any linux environment) is a task on itself that's outside the scope of this write up, but you can read guides [such as this one](https://www.instructables.com/Install-Nodejs-and-Npm-on-Raspberry-Pi/) on the matter. You'll need the right nodejs build for your architecture (uname -m to know your current OS' architecture)

* Now you can install from source. Download the tar.gz from the dizquetv release you want to install or clone the git repository using git. This is for version 1.2.2:

```
cd some_workdir
git clone https://github.com/vexorian/dizquetv.git
cd dizquetv
git checkout 1.2.2
```

* Install packages

```
npm install
```

* Build dizquetv

```
npm run build
```

* Run dizquetv:

```
npm start
```

* You will also need to install a proper ffmpeg version (guide on how to do this on a raspberry this coming soon)



# Docker

Docker images for raspberry PI are not currently available , but we'll hopefully have some eventually.

