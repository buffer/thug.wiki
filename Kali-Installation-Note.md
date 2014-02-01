**Credit goes to:** http://www.makethenmakeinstall.com/2013/03/install-thug-on-kali-linux/

Thanks to Dan @ makethenmakeinstall;  Please note that a few more packages may be required.

**Install Steps:**
**_Install the dependencies that are available in aptitude_**

apt-get -y install subversion libboost-dev libboost-python-dev libboost-thread-dev libboost-system-dev python-pip python-dev libbz2-dev libboost-all-dev python-magic autoconf automake dh-autoreconf

**_Install libemu. Used for shellcode emulation_**

cd 

git clone git://git.carnivore.it/libemu.git

cd libemu

autoreconf -v -i

./configure --enable-python-bindings --prefix=/opt/libemu

make -j4

make install

ldconfig -n /opt/libemu/lib

**_Install pylibemu - used for libemu to talk with python_**

cd

git clone https://github.com/buffer/pylibemu.git

sh -c "echo /opt/libemu/lib > /etc/ld.so.conf.d/pylibemu.conf"

cd pylibemu

python setup.py build

python setup.py install

**_Install some remaining python libraries that are needed_**

pip install beautifulsoup4 zope.interface pymongo cssutils httplib2 pefile chardet html5lib

**_pydot requires pyparsing, but the last version of pyparsing that supports python 2.x is 1.5.7_**

easy_install pyparsing==1.5.7

pip install pydot

**_Change to a working directory and get thug_**

cd /usr/local/src

mkdir thug

cd thug

git clone https://github.com/buffer/thug.git

**_Download, configure and install Google V8_**

svn checkout http://v8.googlecode.com/svn/trunk/ v8

svn checkout http://pyv8.googlecode.com/svn/trunk/ pyv8

**_Patch from thug_**

cp thug/patches/V8-patch* ./

patch -p0 < V8-patch1.diff

**_setup V8 and PyV8_**

export V8_HOME=/usr/local/src/thug/v8/

cd pyv8/

python setup.py build

python setup.py install

**_Make a copy of thug in /opt for use_**

cd ..

cp -ar ./thug/ /opt/thug

**_Make sure python knows where libemu is in this session an permanently_**

export LD_LIBRARY_PATH=/opt/libemu/lib

echo 'export LD_LIBRARY_PATH=/opt/libemu/lib' >> ~/.bashrc

**_Profit!_**

python /opt/thug/src/thug.py -h