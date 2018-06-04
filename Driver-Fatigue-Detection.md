## 프로젝트 개요
안드로이드 스마트폰의 전면 카메라와 Dlib 머신러닝 라이브러리를 이용하여 운전자의 얼굴을 인식하고 EAR(Eye aspect ratio) 공식을 통해 운전자가 눈을 감았는지를 판단하도록 했다.

**1. Dlib**

카메라의 영상으로부터 얼굴을 인식하기 위해 머신러닝 알고리즘을 이용하였고, 이를 위해 Dlib c++ library toolkit을 사용하였다. Dlib는 로봇, 임베디드 기기, 휴대폰 등 범용적으로 이용할 수 있고, face landmark detector 기능을 제공한다. Face land mark detector는 SVM 알고리즘과 shape_predictor_68_face_landmarks 데이터셋을 트레이닝 셋으로 이용하여 얼굴의 각 주요 포인트를 높은 확률로 인식한다.

**2. Android 개발 환경**

스마트폰의 전면카메라 영상으로부터 운전자의 얼굴 영상을 입력 받는다. 따라서 스마트폰 개발 환경 중 가장 대표적인 안드로이드 환경에서 연구가 진행되었다. 안드로이드는 JAVA 언어를 이용하기 때문에 인터프레팅(interpreting)과정을 거치면서 다른 native 언어에 비해 성능이 저하될 수 있다. 따라서 C++로 개발된 dlib library toolkit으로부터 Jni와 Android NDK를 이용한 포팅 과정을 거친 dlib-android를 이용하였다. 

**3. 구현**

Dlib의 facial landmark detector를 이용하면 그림과 같이 영상으로부터 각 얼굴의 68 부분의 랜드마크 배열을 얻을 수 있다. 배열의 37부터 48까지의 인덱스로부터 왼 눈과 오른 눈의 좌표를 얻을 수 있다. 인식된 얼굴의 눈으로부터 사용자가 눈을 감았는지에 대해서는 눈의 좌우 너비와 상하 높이로 부터 계산된 EAR(eyes aspect ratio) 공식을 이용하여 운전자가 눈을 감았는지 떴는지를 인식했다. 양 눈 각각 6 개의 랜드마크의 좌표를 받아 아래 식과 같이 계산하고 EAR 값이 0.2 미만이 되면 눈을 감은 것으로 인식한다.

* _𝐸𝐴𝑅=  (‖𝑝2 −𝑝6‖+‖𝑝3 −𝑝5‖)/2‖𝑝1 −𝑝4‖_ 

위 내용을 통해 안드로이드 스마트폰의 전면 카메라로부터 영상을 입력 받아 운전자가 눈을 감았는지 떴는지를 판단하고 눈을 감은지 일정 시간이 지나면 운전자가 졸고 있다고 판단하여 스마트폰으로 경고음을 울린다.

![졸음 인식 앱 구동사진 1](https://github.com/augdriv/DriverFatigueDetection/blob/master/doc/play_3.png)
![졸음 인식 앱 구동사진 2](https://github.com/augdriv/DriverFatigueDetection/blob/master/doc/play_4.png)

***
## Background

[![사고 기사 1](https://github.com/augdriv/DriverFatigueDetection/blob/master/doc/car_accidents_4.png)](http://www.ytn.co.kr/_ln/0103_201711221111317165 "원문")
[![사고 기사 2](https://github.com/augdriv/DriverFatigueDetection/blob/master/doc/car_accidents_5.png)](http://news20.busan.com/controller/newsController.jsp?newsId=20170103000405 "원문")
[![사고 기사 3](https://github.com/augdriv/DriverFatigueDetection/blob/master/doc/car_accidents_6.png)](http://v.sports.media.daum.net/v/20171129092940117 "원문")

차량 보급 증대에 따라 교통사고가 늘어나면서 이에 대한 HUD를 이용한 네비게이션, 자율 주행과 같이 여러 가지 하드웨어, 소프트웨어 측면의 솔루션들이 개발되고 있다. 하지만 위와 같은 기술은 아직은 상용화되지 않았고, 지금은 스마트폰의 보급과 발달로 대부분의 운전자들이 스마트폰을 네비게이션으로 이용하게 되면서 스마트폰을 통해 여러가지 솔루션들이 제공되고 있다. 대표적으로 스마트폰을 통해서 안전을 대비하여 블랙박스, 운전 점수, 안심 주행 등이 있다. 이 프로젝트에서는 스마트폰 전면 카메라와 머신러닝 알고리즘을 활용하여 운전자의 졸음을 인식할 수 있도록 하였다.

***

## Installation 환경
### Grab the source
`$git clone https://github.com/augdriv/DriverFatigueDetection.git`
### Android Studio / IntelliJ Setting
1. Click 'Open'
2. Select cloned repository URL
3. (Optional) [File] - [Project Structure] - [Project SDK] Select JAVA version(1.8)

***

## 예제 코드

~~~java
    private boolean checkSleep_method(ArrayList<Point> face) {
        ArrayList<Point> leftEye = new ArrayList<Point>();  // 왼쪽 눈 포인트들의 좌표
        ArrayList<Point> rightEye = new ArrayList<Point>(); // 오른쪽 눈 포인트들의 좌표

        double leftEar, rightEar;   //

        // leftEye 초기화
        for (int i = 36; i < 42; ++i) {
            Point p = face.get(i);
            leftEye.add(p);
        }
        // rightEye 초기화
        for (int i = 42; i < 48; ++i) {
            Point p = face.get(i);
            rightEye.add(p);
        }

        rightEar = computeEar(rightEye);
        leftEar = computeEar(leftEye);

        if ((rightEar + leftEar) / 2 < 0.2) {
            // 잔다
            return true;
        }
        else {
            // 안 잔다
            return false;
        }
    }

    double computeEar(ArrayList<Point> eye) {
        double a = (eye.get(1).x - eye.get(5).x)*(eye.get(1).x - eye.get(5).x) + (eye.get(1).y - eye.get(5).y)*(eye.get(1).y - eye.get(5).y);
        double b = (eye.get(2).x - eye.get(4).x)*(eye.get(2).x - eye.get(4).x) + (eye.get(2).y - eye.get(4).y)*(eye.get(2).y - eye.get(4).y);
        double c = (eye.get(0).x - eye.get(3).x)*(eye.get(0).x - eye.get(3).x) + (eye.get(0).y - eye.get(3).y)*(eye.get(0).y - eye.get(3).y);

        double ear = (Math.sqrt(a) + Math.sqrt(b)) / (2.0 + Math.sqrt(c));
        return ear;
    }
~~~

***

## References
* Dlib, http://dlib.net/
* Dlib-android, https://github.com/tzutalin/dlib-android/
* Tereza Soukupova and Jan ´ Cech “Real-Time Eye Blink Detection using Facial Landmarks” Center for Machine Perception, Department of Cybernetics. 21st Computer Vision Winter Workshop. 
* https://www.pyimagesearch.com/2017/04/03/facial-landmarks-dlib-opencv-python/

***