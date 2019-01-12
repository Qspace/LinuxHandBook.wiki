# 1/ Dowload doxygen qt-creator plugin (binary or build from source)
https://github.com/fpoussin/qtcreator-doxygen

# 2/ If you download binay file, copy it to 
sudo cp libDoxygen-0.4.6-qtc4.3.x-x86_64.so /opt/Qt5.9.0/Tools/QtCreator/lib/qtcreator/plugins

# 3/ Install Doxygen
git clone https://github.com/doxygen/doxygen.git

cd doxygen

http://www.doxygen.nl/download.html

mkdir build

cd build

cmake -G "Unix Makefiles" ..

make

4/Install doxygenwizard

apt-file search doxywizard

sudo apt-get install doxygen-gui

5/Install pdflatex for convert latex to pdf
