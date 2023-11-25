cmake: 는 빌드시스템을 만들어주는 generatordla 


Tensorflow의 경우 C++ 
tensorflow-lite 라이브러리를 이용해서 포팅한다. 

tensorflow-lite (build)[https://www.tensorflow.org/lite/guide/build_cmake]
[build](https://www.tensorflow.org/lite/guide/build_cmake)
android기기를 이용해서 포팅하는것은 또 다른일이다. 

tensorflow-lite 가 필요로하는 여러 다른 라이브러리가 있음.. 다 필요한가.. 

makefile에서 command는 반드시 tab으로 들어가야한다. 

Ruy build:https://github.com/google/ruy
->bazel로 설치하려다가 실패하고, cmake로 설치함 
1. git clone 으로 받음 
2. ruy 폴더 안에 build 폴더 만들고 거기서 cmake ..
3. 다시 make 로 빌드함 
