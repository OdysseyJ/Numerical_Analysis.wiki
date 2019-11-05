Numerical Analysis
======
Programming Assignment6
------
###### professor. 박종일</br>
###### 랜덤 넘버 발생시키기.


**1. 개요**


* 이번 과제는 랜덤한 숫자를 발생시키는 distribution 함수를 작성하는 과제입니다.</br>
* Uniform distribution, Gaussian distribution을 이용한다.


**2. 과제 설명**
* __Uniform distribution, Gaussian distribution__
  * Uniform distribution : 설정한 범위 내 랜덤한 난수를 발생시킴.
  * Gaussian distribution : 평균과 표준편차를 이용해서 난수를 발생시킴.

* __입력 형식__
  * ./Assignment6 을 통해 실행시킨다.
  * console에 특정 N값을 입력한다.

<img width="321" alt="스크린샷 2019-11-05 오후 4 20 33" src="https://user-images.githubusercontent.com/23691933/68186765-44022e80-ffe8-11e9-8c2b-f903eb60253f.png">

* __출력 형식__
  * 파일에 랜덤 넘버를 출력한다.
  * gaussian.txt = gaussian distribution 함수를 통해 발생시킨 random number이다.
  * result.txt = uniform distribution 함수를 통해 발생시킨 random number이다.

<img width="382" alt="스크린샷 2019-11-05 오후 4 20 30" src="https://user-images.githubusercontent.com/23691933/68186762-44022e80-ffe8-11e9-84c2-de1f16674fe7.png">

* __주의 사항__
  * uniform distribution의 범위 = [-3,2]
  * gaussian distribution의 범위 = [-3s, 3s] = [-4.5, 4.5]
  * 주어진 구간을 100개로 분할한다.
 
**3. 사용언어 / 환경**


**C/MAC**


---
**[실행 결과]**

[n=100]

<img width="910" alt="스크린샷 2019-11-05 오후 3 59 57" src="https://user-images.githubusercontent.com/23691933/68186826-67c57480-ffe8-11e9-9553-cc587cbceca6.png">

[n=1000]

<img width="1076" alt="스크린샷 2019-11-05 오후 3 56 03" src="https://user-images.githubusercontent.com/23691933/68186824-672cde00-ffe8-11e9-8e9e-cc666215534d.png">

[n=10000]

<img width="888" alt="스크린샷 2019-11-05 오후 4 03 03" src="https://user-images.githubusercontent.com/23691933/68186827-67c57480-ffe8-11e9-9f53-64bbcf020e4f.png">

[n=100000]

<img width="901" alt="스크린샷 2019-11-05 오후 4 05 13" src="https://user-images.githubusercontent.com/23691933/68186828-67c57480-ffe8-11e9-90f2-107d2798ee47.png">


**[결과에 대한 분석]**

uniform distribution을 통해서 랜덤한 수를 발생시키면 전체 구간인 [-3, 2]에 고르게 분포한다.


gaussian distribution을 통해서 랜덤한 수를 발생시키면 가운데 평균값을 기준으로 점점 분포가 줄어드는 모자 형태를 보였다.


n이 100, 1000, 10000, 100000 순으로 중가할 때 마다 숫자 분포의 차이가 더욱 뚜렷하게 나타났다.


**[전체 소스코드]**


[Assignment6.c]

```c
#include <stdio.h>
#include <time.h>
#include <math.h>
#define IA 16807
#define IM 2147483647
#define AM (1.0/IM)
#define IQ 127773
#define IR 2836
#define NTAB 32
#define NDIV (1+(IM-1)/NTAB)
#define EPS 1.2e-7
#define RNMX (1.0-EPS)

// uniform distribution
float uniform(long *idum)
{
	int j;
	long k;
	static long iy = 0;
	static long iv[NTAB];
	float temp;

	if (*idum <= 0 || !iy) {
		if (-(*idum) < 1) *idum = 1;
		else *idum = -(*idum);
		for (j = NTAB + 7; j >= 0; j--) {
			k = (*idum) / IQ;
			*idum = IA*(*idum - k*IQ) - IR*k;
			if (*idum < 0) *idum += IM;
			if (j < NTAB) iv[j] = *idum;
		}
		iy = iv[0];
	}
	k = (*idum) / IQ;
	*idum = IA*(*idum - k*IQ) - IR*k;
	if (*idum < 0) *idum += IM;
	j = iy / NDIV;
	iy = iv[j];
	iv[j] = *idum;
	if ((temp = AM*iy) > RNMX) return RNMX;
	else return temp;
}
#undef IA
#undef IM
#undef AM
#undef IQ
#undef IR
#undef NTAB
#undef NDIV
#undef EPS
#undef RNMX

// gaussian distribution
float gasdev(long *idum)
{
	static int iset = 0;
	static float gset;
	float fac, rsq, v1, v2;

	if (*idum < 0) iset = 0;
	if (iset == 0) {
		do {
			v1 = 2.0*uniform(idum) - 1.0;
			v2 = 2.0*uniform(idum) - 1.0;
			rsq = v1*v1 + v2*v2;
		} while (rsq >= 1.0 || rsq == 0.0);
		fac = sqrt(-2.0*log(rsq) / rsq);
		gset = v1*fac;
		iset = 1;
		return v2*fac;
	}
	else {
		iset = 0;
		return gset;
	}
}

int main(void) {
	int i, GEN;
	scanf("%d", &GEN);
	long t = -(long)time(NULL);
	FILE* fd = fopen("result.txt", "w");
    // uniform distribution을 이용한 랜덤넘버
	for (i = 0; i < GEN; i++) {
		fprintf(fd, "%f\n", uniform(&t) * 5.0f - 3.0f);
	}
	fclose(fd);
	fd = fopen("gaussian.txt", "w");
    // gaussian distribution을 이용한 랜덤넘버
	for (i = 0; i < GEN; i++) {
        // 3s초과 -> 4.5f로 취급
        if (1.5f * gasdev(&t) + 0.5f > 1.5f*3){
            fprintf(fd, "%f\n", 4.5f);
        }
        // 3s이하 -> -4.5f로 취급
        else if (1.5f * gasdev(&t) + 0.5f < -1.5f*3){
            fprintf(fd, "%f\n", -4.5f);
        }
        else{
            fprintf(fd, "%f\n", 1.5f * gasdev(&t) + 0.5f);
        }
	}
	fclose(fd);
	return 0;
}
```