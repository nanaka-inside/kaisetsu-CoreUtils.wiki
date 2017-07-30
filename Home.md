Welcome to the kaisetsu-CoreUtils wiki!

# how to build

```
# yum install docker -y
# service start docker # maybe
# docker run -p 8080:8080 tboffice/texlive2015-jenkins
```

- access to jenkins
- job settings of the shell

```
rm -rf kaisetsu-CoreUtils # not install jenkins github plugin
git clone https://github.com/nanaka-inside/kaisetsu-CoreUtils.git
cd kaisetsu-CoreUtils
# git checkout 6th
PATH=${PATH}:/usr/local/texlive/2015/bin/x86_64-linux/ make latexpdfja
```
