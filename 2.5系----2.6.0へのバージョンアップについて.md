# 2.5系 -> 2.6.0へのバージョンアップについて
## 基本事項
- [2.6.0](https://github.com/drecom/docker-centos-ruby/blob/2.6.0/Dockerfile)以降のバージョンより使用しないパッケージを排除し`gem install rails && rails new`が最低限できる状態のDocker imageを提供する方針となります
- 2.6.0以降では、それ以外のパッケージを使用する場合は自前のDockerfileでbuildしていただく必要があります

## バージョンアップ時の注意事項
- 2.6.0以降のDockerfileでは、2.5系の時に使われていた一部のパッケージは使用できません
- 一部のgemやRake taskが実行できないという不具合が発生する可能性があります

# 対応
## [drecom/centos-rails](https://github.com/drecom/drecom-centos-rails)を利用する
- 今回のアップデートより、[drecom/centos-rails](https://github.com/drecom/drecom-centos-rails)を作成します
  - ruby 2.6系の実行環境 + 弊社Drecomでよく使うgemなどが最低限動く + node.js, yarnをインストールしたimage
- Railsを使いたい場合はこちらをご利用ください

## 従来通りのパッケージが入ったDockerfileを作りたい
- 本イメージを用いて、従来のパッケージが入ったDocker imageを作成したい場合は以下のコマンドをDockerfileに追加してください

```
RUN yum install -y \
    epel-release \
    openssl-devel \
    readline-devel\
    zlib-devel \
    wget \
    curl \
    dtach \
    vim \
    hash-slinger \
    bzip2 \
    tar \
    ImageMagick \
    ImageMagick-devel \
    libffi-devel \
    libxslt-devel \
    mysql \
    redis \
    python \
&&  yum groupinstall "Development Tools" -y \
&&  yum clean all
```
# 補足
## 2.6以降でインストールしなくなったもの
- [docker-centos-base/Dockerfile at master · drecom/docker-centos-base · GitHub](https://github.com/drecom/docker-centos-base/blob/master/Dockerfile#L11)
```
epel-release
openssl-devel
readline-devel
zlib-devel
wget
curl
git
dtach 
vim
hash-slinger
bzip2
tar
ImageMagick
ImageMagick-devel
libffi-devel
mysql
mysql-devel
libxslt-devel
redis
python
```

- [docker-centos-base/Dockerfile at master · drecom/docker-centos-base · GitHub](https://github.com/drecom/docker-centos-base/blob/master/Dockerfile#L32)
```
autoconf         
automake
bison  
byacc            
cscope           
ctags            
diffstat         
doxygen          
elfutils         
flex             
gcc-c++          
gcc-gfortran     
gettext          
indent           
intltool         
libtool          
patch            
patchutils       
rcs              
redhat-rpm-config
rpm-build        
rpm-sign         
subversion       
swig             
systemtap        
apr              
apr-util         
avahi-libs       
boost-date-time  
boost-system     
boost-thread     
bzip2            
dwz              
dyninst          
efivar-libs      
emacs-filesystem 
file             
gdb              
gettext-common-devel
gettext-devel    
gettext-libs     
gnutls           
kernel-debug-devel
libcroco         
libdwarf         
libgfortran      
libmodman        
libproxy         
libquadmath      
libquadmath-devel
libstdc++-devel  
libunistring     
m4               
mokutil          
neon             
nettle           
pakchois         
perl-Data-Dumper 
perl-Test-Harness
perl-Thread-Queue
perl-XML-Parser  
perl-srpm-macros 
subversion-libs  
systemd-sysv     
systemtap-client 
systemtap-devel  
systemtap-runtime
trousers         
unzip            
zip              
systemd          
systemd-libs
```

- その他
  - node.js
  - yarn
  - pip
  - s3cmd 
  - phantomjs
  - dockerize