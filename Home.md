1.编译caffe
cmake -DBUILD_SHARED_LIB=ON  -DBLAS=open  ..
make -j 12 && make install  
make all runtest

注意点：caffe中增加hdf5_hl库，在cmake/Dependencies.cmake文件中增加：
list(APPEND Caffe_LINKER_LIBS ${HDF5_HL_LIBRARIES})

2.编译face_segmentation
cmake -D CMAKE_C_COMPILER=/usr/bin/gcc-5 -D CMAKE_CXX_COMPILER=/usr/bin/g++-5 ..

-D  WITH_QT=ON

3.编译boost
./bootstrap.sh --with-libraries=all --with-toolset=gcc
./b2 toolset=gcc
./b2 install --prefix=/usr/lib/x86_64-linux-gnu/


4.编译hdf5(hdf5使用1.8.19版本)
gunzip < hdf5-X.Y.Z.tar.gz | tar xf -
cd hdf5-X.Y.Z
./configure --prefix=/usr/local/hdf5 --enable-cxx --enable-fortran<more configure_flags>
make
make check                # run test suite.
make install
make check-install        # verify installation.


5.编译face-swap出错可能：需要增加HDF5库
You also need to link to libhdf5_hl_cpp.so and libhdf5_cpp.so. Add /path/to/libhdf5_hl_cpp.so and /path/to/libhdf5_cpp.so to target_link_libraries(face_swap ... ) in ./face_swap/CMakeLists.txt (after variable ${HDF5_LIBRARIES})



6.g++升级
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install software-properties-common
sudo apt-get upgrade
sudo apt-get install gcc-4.8 g++-4.8
sudo apt-get install gcc-4.9 g++-4.9
sudo apt-get install gcc-5 g++-5	
g++更新软链接
update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 54 \
 --slave /usr/bin/g++ g++ /usr/bin/g++-5 \
 --slave /usr/bin/gcc-ar gcc-ar /usr/bin/gcc-ar-5 \
 --slave /usr/bin/gcc-nm gcc-nm /usr/bin/gcc-nm-5 \
 --slave /usr/bin/gcc-ranlib gcc-ranlib /usr/bin/gcc-ranlib-5 \
 --slave /usr/bin/gfortran gfortran /usr/bin/gfortran-5


update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.9 60  \
 --slave /usr/bin/g++ g++ /usr/bin/g++-4.9  \
 --slave /usr/bin/gcc-ar gcc-ar /usr/bin/gcc-ar-4.9  \
 --slave /usr/bin/gcc-nm gcc-nm /usr/bin/gcc-nm-4.9  \
 --slave /usr/bin/gcc-ranlib gcc-ranlib /usr/bin/gcc-ranlib-4.9  \
 --slave /usr/bin/gfortran gfortran /usr/bin/gfortran-4.9
 
7.设置动态库环境变量
在~/目录下打开.bashrc文件，设置环境变量如下：
LD_LIBRARY_PATH=dir：$LD_LIBRARY_PATH    
export LD_LIBRARY_PATH    

8.使用std++ 14版本
在CMakeList.txt中增加
set(CMAKE_CXX_STANDARD 14)
add_definitions(-D_GLIBCXX_USE_CXX11_ABI=0)

9.QT相关
export DISPLAY=:0.0
export QT_PLUGIN_PATH=/home/zmce/anaconda2/plugins

10.若不使用QT，则需要做：
(1)face_swap/CMakeList.txt中target_link_libraries增加：
"/usr/lib/x86_64-linux-gnu/libglut.so"

(2)修改代码face_swap_image.cpp和face_swap_batch.cpp
#include <GL/freeglut.h>
#if 0
        QApplication a(argc, argv);

        QSurfaceFormat surfaceFormat;
        surfaceFormat.setMajorVersion(1);
        surfaceFormat.setMinorVersion(5);

        QOpenGLContext openGLContext;
        openGLContext.setFormat(surfaceFormat);
        openGLContext.create();
        if (!openGLContext.isValid()) return -1;

        QOffscreenSurface surface;
        surface.setFormat(surfaceFormat);
        surface.create();
        if (!surface.isValid()) return -2;

        openGLContext.makeCurrent(&surface);
#else
		// Initialize OpenGL context
		int width  = 640;
		int height = 640;
		glutInit(&argc, argv);
		glutInitDisplayMode(GLUT_DEPTH | GLUT_DOUBLE | GLUT_RGBA);
		glutInitContextVersion(1, 5);
		glutInitContextFlags(GLUT_FORWARD_COMPATIBLE | GLUT_DEBUG);
		glutInitWindowSize(width, height);
		glutCreateWindow("face_swap_image");
#endif

