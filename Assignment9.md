Numerical Analysis
======
Programming Assignment9
------
###### professor. 박종일</br>
###### Linear Data Fitting.


**1. 개요**


* 이번 과제는 주어진 데이터를 Linear하게 Fitting하는 문제입니다. 데이터가 주어지면, 주어진 데이터를 최적으로 Fitting하는 best set of parameters를 구해내면 되는 문제입니다.</br>


**2. 과제 설명**
* Linear Data Fitting

<img width="283" alt="스크린샷 2019-11-30 오후 3 13 24" src="https://user-images.githubusercontent.com/23691933/69896551-3b510e00-1384-11ea-864c-5bb80c6e4d0f.png"><br>
분포된 데이터들을 가장 잘 표현할 수 있는 Linear한 특정 값들을 구해내는 기법입니다.



* __실행__
  * console을 이용해 실행, 원하는 데이터 파일 입력.


<img width="481" alt="스크린샷 2019-11-30 오후 3 19 58" src="https://user-images.githubusercontent.com/23691933/69896621-ff6a7880-1384-11ea-91b7-4a53f6ad7eb5.png">


* __출력 형식__
  * console에 출력.


<img width="380" alt="스크린샷 2019-11-30 오후 3 20 07" src="https://user-images.githubusercontent.com/23691933/69896622-ff6a7880-1384-11ea-967c-b1a2fc99fdf3.png">



**3. 사용언어 / 환경**


**C++/Mac OS**


---
**[실행 결과]**


각각의 fitdata들에 대한 실행 결과 화면입니다.

[fitdata1.dat]

<img width="380" alt="스크린샷 2019-11-30 오후 3 20 07" src="https://user-images.githubusercontent.com/23691933/69896622-ff6a7880-1384-11ea-967c-b1a2fc99fdf3.png">


[fitdata2.dat]

<img width="364" alt="스크린샷 2019-11-30 오후 3 20 17" src="https://user-images.githubusercontent.com/23691933/69896623-ff6a7880-1384-11ea-90a4-fbc2abf26e9c.png">


[fitdata3.dat]

<img width="367" alt="스크린샷 2019-11-30 오후 3 20 26" src="https://user-images.githubusercontent.com/23691933/69896624-ff6a7880-1384-11ea-8393-70fa2155e9d2.png">


---
**[결과에 대한 분석]**


[fitdata 양식]

<img width="252" alt="스크린샷 2019-11-30 오후 2 57 30" src="https://user-images.githubusercontent.com/23691933/69896958-7b19f480-1388-11ea-81fb-948f8d08ea23.png">

 * 주어진 fitdata는, fitting 전의 데이터 (x,y), 그리고 fitting 후의 데이터 (x프라임) (y프라임)로 나눌 수 있습니다. x,y는 fitting전의 좌표값이며, fitting후에 나오는 x프라임과 y프라임은 각각 독립된 결과값입니다. 따라서 주어진 결과 a1, a2, a3 // a4, a5, a6는 서로 독립적인 값입니다.
 * 따라서 우리는 J^T * J * (x,y) = J(x프라임)과, J^T * J * (x,y) = J(y프라임)값을 각각 독립적으로 계산하면 됩니다.


[데이터 fitting 방식]
 * 데이터 fitting은 이전 x,y좌표와 fitting후의 x프라임,y프라임의 좌표를 통해 데이터를 fitting시키는 최적의 계수(여기서는 a)를 찾아내는 방식입니다.

<img width="286" alt="스크린샷 2019-11-30 오후 2 57 25" src="https://user-images.githubusercontent.com/23691933/69896959-7ce3b800-1388-11ea-84ef-da301134225a.png">

 * 최적의 계수를 찾기 위해서, 우리는 jacobian matrix를 이용합니다. (여기서는 c가 구하려는 최적의 계수임)

<img width="281" alt="스크린샷 2019-11-30 오후 2 57 14" src="https://user-images.githubusercontent.com/23691933/69896960-7ce3b800-1388-11ea-92f2-6887134f1399.png">

 * 해당 식을 사용해 fitdata1, fitdata2, fitdata3의 최적의 계수를 각각 구해내면, 아래와 같은 결과를 얻을 수 있고, 이는 해당 파일의 데이터들을 가장 잘 fitting시키는 계수입니다.
<img width="380" alt="스크린샷 2019-11-30 오후 3 20 07" src="https://user-images.githubusercontent.com/23691933/69897059-ae10b800-1389-11ea-8d84-d36824e87601.png">

<img width="364" alt="스크린샷 2019-11-30 오후 3 20 17" src="https://user-images.githubusercontent.com/23691933/69897060-aea94e80-1389-11ea-8670-2547f34b879a.png">

<img width="367" alt="스크린샷 2019-11-30 오후 3 20 26" src="https://user-images.githubusercontent.com/23691933/69897061-aea94e80-1389-11ea-92f4-66467d0b99d4.png">

---
**[전체 소스코드]**


[Assignment9.c]

```c
// written by odysseyj
// HYU_2015004239 정성운
// https://github.com/OdysseyJ

#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#define SWAP(a,b) {temp=(a);(a)=(b);(b)=temp;}
#define NR_END 1
#define FREE_ARG char*
#define TINY 1.0e-20

extern int err = 0;
extern float det = 1.0;

void nrerror(char msg[]);
float *vector(long nl, long nh);
void free_vector(float *v, long nl, long nh);
void ludcmp(double a[][4], int n, int *indx, float *d);
void lubksb(double a[][4], int n, int *indx, double b[]);

int main(void) {
	double x[200], y[200], x1[200], y1[200];

    double J_tranJ[4][4], J[200][4], tranJ[4][200];
    
    double sol[4];
    char fileName[50];
    int indx[4];
    int count = 0;
    int i, j, k;
	double temp;
	float d;
    
    // 파일 읽기
    printf("filename: ");
    scanf("%s", fileName);
    FILE *fp = fopen(fileName, "r");
    while (fscanf(fp, "%lf", &temp) != EOF) x[count] = temp, fscanf(fp, "%lf %lf %lf", &y[count], &x1[count], &y1[count]), count++;
    // 파일 읽기 종료
    
    // Jacovian Transpose, Jacovian matrix 채우기
    for (i = 0; i < count; i++) {
        tranJ[1][i + 1] = J[i + 1][1] = x[i];
        tranJ[2][i + 1] = J[i + 1][2] = y[i];
        tranJ[3][i + 1] = J[i + 1][3] = 1;
    }
    
    // J^T * J  채우기
    for (i = 1; i <= 3; i++){
        for (j = 1; j <= 3; j++){
            J_tranJ[i][j] = 0;
        }
    }
    for (i = 1; i <= 3; i++){
        for (j = 1; j <= 3; j++){
            for (k = 1; k <= count; k++){
                J_tranJ[i][j] += tranJ[i][k] * J[k][j];
            }
        }
    }
    
    // 우항 만들기.
	sol[1] = sol[2] = sol[3] = 0;
	for (i = 1; i <= count; i++) {
		sol[1] += x[i - 1] * x1[i - 1];
		sol[2] += y[i - 1] * x1[i - 1];
		sol[3] += x1[i - 1];
	}
    
    // J_tranJ 매트릭스 다시 분해하기. (LU backsubstitution 사용을 위해)
	ludcmp(J_tranJ, 3, indx, &d);
    
    // lu back substitution으로 정답 구하기
	lubksb(J_tranJ, 3, indx, sol);
    
    printf("Linear Data Fitting\n");
    printf("Solutions)\n");
    for (i = 1; i <= 3; i++) {
        printf("a[%d]: %lf\n", i, sol[i]);
    }
    
    // 우항 만들기.
	sol[1] = sol[2] = sol[3] = 0;
	for (j = 1; j <= count; j++) {
		sol[1] += x[j - 1] * y1[j - 1];
		sol[2] += y[j - 1] * y1[j - 1];
		sol[3] += y1[j - 1];
	}
    
    // J_tranJ 매트릭스 다시 분해하기.
	lubksb(J_tranJ, 3, indx, sol);
    
    // LU back substitution으로 정답 구하기.
    for (i = 1; i <= 3; i++) {
        printf("a[%d]: %lf\n", i + 3, sol[i]);
    }
	return 0;
}

void nrerror(char msg[]) {
    printf("%s", msg);
    exit(1);
}

float *vector(long nl, long nh)
/* allocate a float vector with subscript range v[nl..nh] */
{
    float *v;
    v = (float *)malloc((size_t)((nh - nl + 1 + NR_END) * sizeof(float)));
    if (!v) nrerror("allocation failure in vector()");
    return v - nl + NR_END;
}

void free_vector(float *v, long nl, long nh)
/* free a float vector allocated with vector() */
{
    free((FREE_ARG)(v + nl - NR_END));
}

// LU_decomposition
void ludcmp(double a[][4], int n, int *indx, float *d)
{
    int i, imax, j, k;
    float big, dum, sum, temp;
    float *vv;
    vv = vector(1, n);
    *d = 1.0;
    for (i = 1; i <= n; i++) {
        big = 0.0;
        for (j = 1; j <= n; j++)
            if ((temp = fabs(a[i][j])) > big) big = temp;
        if (big == 0.0) {
            printf("Singular matrix in routine ludcmp\n");
            err++;
            return;
        }
        vv[i] = 1.0 / big;
    }
    for (j = 1; j <= n; j++) {
        for (i = 1; i<j; i++) {
            sum = a[i][j];
            for (k = 1; k<i; k++) sum -= a[i][k] * a[k][j];
            a[i][j] = sum;
        }
        big = 0.0;
        for (i = j; i <= n; i++) {
            sum = a[i][j];
            for (k = 1; k<j; k++)
                sum -= a[i][k] * a[k][j];
            a[i][j] = sum;
            if ((dum = vv[i] * fabs(sum)) >= big) {
                big = dum;
                imax = i;
            }
        }
        if (j != imax) {
            for (k = 1; k <= n; k++) {
                dum = a[imax][k];
                a[imax][k] = a[j][k];
                a[j][k] = dum;
            }
            *d = -(*d);
            vv[imax] = vv[j];
        }
        indx[j] = imax;
        if (a[j][j] == 0.0) a[j][j] = TINY;
        if (j != n) {
            dum = 1.0 / (a[j][j]);
            for (i = j + 1; i <= n; i++) a[i][j] *= dum;
        }
    }
    free_vector(vv, 1, n);
}

// LU_backsubstitution
void lubksb(double a[][4], int n, int *indx, double b[])
{
    int i, ii = 0, ip, j;
    float sum;
    for (i = 1; i <= n; i++) {
        ip = indx[i];
        sum = b[ip];
        b[ip] = b[i];
        if (ii)
            for (j = ii; j <= i - 1; j++) sum -= a[i][j] * b[j];
        else if (sum) ii = i;
        b[i] = sum;
    }
    for (i = n; i >= 1; i--) {
        sum = b[i];
        for (j = i + 1; j <= n; j++) sum -= a[i][j] * b[j];
        b[i] = sum / a[i][i];
    }
}
```

[Line42]
```c
    // Jacovian Transpose, Jacovian matrix 채우기
    for (i = 0; i < count; i++) {
        tranJ[1][i + 1] = J[i + 1][1] = x[i];
        tranJ[2][i + 1] = J[i + 1][2] = y[i];
        tranJ[3][i + 1] = J[i + 1][3] = 1;
    }
```

<img width="686" alt="스크린샷 2019-11-30 오후 4 05 32" src="https://user-images.githubusercontent.com/23691933/69897184-46f40300-138b-11ea-8e68-30db41f59844.png">

해당 방식으로 jacobvian matrix 채우는 코드입니다.

[Line64]
```c
    // 우항 만들기.
	sol[1] = sol[2] = sol[3] = 0;
	for (i = 1; i <= count; i++) {
		sol[1] += x[i - 1] * x1[i - 1];
		sol[2] += y[i - 1] * x1[i - 1];
		sol[3] += x1[i - 1];
	}
```

<img width="281" alt="스크린샷 2019-11-30 오후 2 57 14" src="https://user-images.githubusercontent.com/23691933/69896960-7ce3b800-1388-11ea-92f2-6887134f1399.png">

해당 식에 대한 우항을 만드는 코드입니다.

[Line71]
```c
        // J_tranJ 매트릭스 다시 분해하기. (LU backsubstitution 사용을 위해)
	ludcmp(J_tranJ, 3, indx, &d);
    
    // lu back substitution으로 정답 구하기
	lubksb(J_tranJ, 3, indx, sol);
    
    printf("Linear Data Fitting\n");
    printf("Solutions)\n");
    for (i = 1; i <= 3; i++) {
        printf("a[%d]: %lf\n", i, sol[i]);
    }
```

<img width="281" alt="스크린샷 2019-11-30 오후 2 57 14" src="https://user-images.githubusercontent.com/23691933/69896960-7ce3b800-1388-11ea-92f2-6887134f1399.png">


해당 식에서 좌항을 만드는 코드입니다.
Ax=b의 꼴로 만들어서, backsubstitution을 이용해 답을 구합니다. sol에 답이 설정되어 있으므로 이를 출력합니다.