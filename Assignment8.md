Numerical Analysis
======
Programming Assignment8
------
###### professor. 박종일</br>
###### Open CV와 Bilinear interpolation을 이용해 이미지 Resampling 하기.


**1. 개요**


* 이번 과제는 Open CV와 Bilinear interpolation을 이용해 이미지를 Resampling 하는 과제입니다.</br>


**2. 과제 설명**
* Bilinear interpolation(양선형 보간법)
  * (출처 : http://blog.naver.com/dic1224/220841161411)
<img width="764" alt="스크린샷 2019-11-19 오후 2 11 03" src="https://user-images.githubusercontent.com/23691933/69118343-7f1b5c00-0ad6-11ea-8f05-0425d36b13bc.png">



* __실행__
  * xcode를 이용해 실행


<img width="721" alt="스크린샷 2019-11-19 오후 2 12 36" src="https://user-images.githubusercontent.com/23691933/69118403-b25deb00-0ad6-11ea-80e3-1b7a40d4da09.png">


* __출력 형식__
  * 파일 형태로 출력 (scaledTiger.jpg)


<img width="619" alt="스크린샷 2019-11-19 오후 2 01 52" src="https://user-images.githubusercontent.com/23691933/69118432-d7525e00-0ad6-11ea-8ca4-7a93019f5336.png">



**3. 사용언어 / 환경**


**C++/Mac OS**


---
**[프로젝트 실행을 위해]**

Mac OS에서는 visual Studio에 대한 호환성이 낮아서, Xcode를 통해 OpenCV 프로젝트를 진행했습니다.


먼저, OpenCV를 Xcode에서 사용하기 위해, 아래 사이트를 참고하여 Xcode에서 OpenCV 라이브러리에 링커 플래그를 걸어서 라이브러리를 사용할 수 있게끔 했습니다.

https://dgrld.tistory.com/34


이때 위의 사이트와 다른점이라고 하면, 현재는 opencv4 버전이기 때문에 Build Settings에서 Header Search Paths를 아래와 같이 2개를 주고, 링커 플래그를 아래와 같이 걸어줬습니다.


<img width="506" alt="스크린샷 2019-11-19 오후 2 17 57" src="https://user-images.githubusercontent.com/23691933/69118614-77a88280-0ad7-11ea-9c81-ac1b703c21d5.png">


<img width="328" alt="스크린샷 2019-11-19 오후 2 19 06" src="https://user-images.githubusercontent.com/23691933/69118682-a161a980-0ad7-11ea-8ad8-2a37b3c9d59a.png">


이후 프로젝트 생성 > Command Line > C++ 선택 하셔서 프로젝트 만들어 줍니다.

<img width="801" alt="스크린샷 2019-11-19 오후 2 20 38" src="https://user-images.githubusercontent.com/23691933/69118787-fd2c3280-0ad7-11ea-828e-55782e8544f6.png">


<img width="737" alt="스크린샷 2019-11-19 오후 2 20 47" src="https://user-images.githubusercontent.com/23691933/69118788-fd2c3280-0ad7-11ea-91a2-17976abef636.png">


<img width="733" alt="스크린샷 2019-11-19 오후 2 20 58" src="https://user-images.githubusercontent.com/23691933/69118789-fd2c3280-0ad7-11ea-9c80-21f22b53113d.png">



이후에 소스코드의 main.cpp 파일과 tiger.jpg 파일을 복사하셔서 테스트하시면 되는데, 이때 main.cpp 파일에서 tiger.jpg파일과 tiger.jpg파일을 스케일링 했을때 나오는 결과 파일의 경로를 자신의 컴퓨터에 맞추어 설정해주시면 됩니다.


<img width="606" alt="스크린샷 2019-11-19 오후 2 25 30" src="https://user-images.githubusercontent.com/23691933/69118966-7c216b00-0ad8-11ea-8b3b-07d8be73bcb1.png">


<img width="585" alt="스크린샷 2019-11-19 오후 2 25 40" src="https://user-images.githubusercontent.com/23691933/69118965-7c216b00-0ad8-11ea-81d4-69b1b409523f.png">

---
**[실행 결과]**


실행을 누르면 나오는 콘솔 입력창


<img width="255" alt="스크린샷 2019-11-19 오후 2 01 23" src="https://user-images.githubusercontent.com/23691933/69118972-817eb580-0ad8-11ea-8dab-4be0fa6ae177.png">


실행 전


<img width="620" alt="스크린샷 2019-11-19 오후 2 01 32" src="https://user-images.githubusercontent.com/23691933/69118973-82174c00-0ad8-11ea-919b-4b87a0f36d53.png">


scale 설정 2


<img width="295" alt="스크린샷 2019-11-19 오후 2 01 47" src="https://user-images.githubusercontent.com/23691933/69118974-82174c00-0ad8-11ea-97cd-02f63d26fb4b.png">


실행 후


<img width="619" alt="스크린샷 2019-11-19 오후 2 01 52" src="https://user-images.githubusercontent.com/23691933/69118975-82174c00-0ad8-11ea-9d14-de3e8a0e7ea8.png">

---
**[결과에 대한 분석]**


<tiger.jpg>


<img width="641" alt="스크린샷 2019-11-19 오후 2 02 06" src="https://user-images.githubusercontent.com/23691933/69119114-e76b3d00-0ad8-11ea-9b3e-62469aac61dc.png">


<scaledTiger.jpg>


<img width="954" alt="스크린샷 2019-11-19 오후 2 02 15" src="https://user-images.githubusercontent.com/23691933/69119117-e76b3d00-0ad8-11ea-82c5-febcde7687e2.png">


보고서 상에서는 잘 나타나지 않지만, 파일 크기가 상당히 확장되고, 파일의 선명도가 살짝 낮아진 것을 알 수 있다.


<img width="619" alt="스크린샷 2019-11-19 오후 2 01 52" src="https://user-images.githubusercontent.com/23691933/69119288-724c3780-0ad9-11ea-9ef3-7e636670fb1f.png">


---
**[전체 소스코드]**


[main.cpp]

```c++
//
//  main.cpp
//  opencv
//
//  Created by MacBookPro on 19/11/2019.
//  Copyright © 2019 MacBookPro. All rights reserved.
//
#include <iostream>
#include <opencv2/opencv.hpp>

using namespace std;
using namespace cv;

int main(int argc, const char * argv[]) {
    
    // 크기 입력받기.
    double size;
    printf("Input the size: ");
    scanf("%lf", &size);
    
    // 원본 tiger.jpg 이미지.
    Mat image;
    image = imread("/Users/macbook/Desktop/opencv/opencv/tiger.jpg", IMREAD_COLOR);
    
    // 이미지 못찾은 경우 예외처리
    if (image.empty())
    {
        cout << "Could not open or find the image" << endl;
        return -1;
    }
    
    // 출력하고자 하는 이미지 파일
    Mat scaledImage(image.rows * size, image.cols * size, CV_8UC3, Scalar(0));
    
    // image scaling
    for(int r = 0; r < scaledImage.rows; r++)
    {
        for(int c = 0; c < scaledImage.cols; c++)
        {
            int pc = (int)(c / size);
            int pr = (int)(r / size);

            double fc1 = (double)c / (double)size - (double)pc;
            double fc2 = 1 - fc1;
            double fr1 = (double)r / (double)size - (double)pr;
            double fr2 = 1 - fr1;

            double w1 = fc2 * fr2;
            double w2 = fc1 * fr2;
            double w3 = fc2 * fr1;
            double w4 = fc1 * fr1;

            Vec3b P1 = image.at<Vec3b>(pr, pc);
            Vec3b P2 = image.at<Vec3b>(pr, pc < image.cols - 1? pc + 1 : pc);
            Vec3b P3 = image.at<Vec3b>(pr < image.rows - 1? pr + 1 : pr, pc);
            Vec3b P4 = image.at<Vec3b>(pr < image.rows - 1? pr + 1 : pr, pc < image.cols - 1? pc + 1 : pc);
            scaledImage.at<Vec3b>(r, c) = w1 * P1 + w2 * P2 + w3 * P3 + w4 * P4;
        }
    }
    
    // 이미지 해당 경로에 만들기.
    imwrite("/Users/macbook/Desktop/opencv/opencv/scaledTiger.jpg", scaledImage);

    return 0;
}
```