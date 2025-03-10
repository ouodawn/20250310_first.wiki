C언어의 주요 문법을 간단하게 정리해 드릴게요!

### 1. **변수 선언 및 데이터 타입**
C언어에서는 변수를 선언할 때, 변수의 타입을 명시해야 합니다. 기본적인 데이터 타입은 다음과 같습니다.

- `int` : 정수형
- `float` : 실수형 (단정도)
- `double` : 실수형 (배정도)
- `char` : 문자형
- `void` : 반환값이 없는 함수에 사용

예시:
```c
int num = 10;       // 정수형 변수
float pi = 3.14;    // 실수형 변수
char letter = 'A';  // 문자형 변수
```

### 2. **입력과 출력**
- **출력**: `printf()` 함수 사용
- **입력**: `scanf()` 함수 사용

예시:
```c
#include <stdio.h>

int main() {
    int num;
    printf("정수를 입력하세요: ");
    scanf("%d", &num);   // 정수 입력
    printf("입력한 정수는 %d입니다.\n", num);
    return 0;
}
```

### 3. **조건문 (if, else)**
조건문은 특정 조건을 만족할 때 실행할 코드를 지정할 때 사용합니다.

예시:
```c
#include <stdio.h>

int main() {
    int num = 10;
    if (num > 0) {
        printf("num은 양수입니다.\n");
    } else {
        printf("num은 음수입니다.\n");
    }
    return 0;
}
```

### 4. **반복문 (for, while, do-while)**
반복문은 일정 조건을 만족하는 동안 계속해서 특정 작업을 반복하는 구조입니다.

- `for`문
```c
#include <stdio.h>

int main() {
    for (int i = 0; i < 5; i++) {
        printf("%d\n", i);
    }
    return 0;
}
```

- `while`문
```c
#include <stdio.h>

int main() {
    int i = 0;
    while (i < 5) {
        printf("%d\n", i);
        i++;
    }
    return 0;
}
```

- `do-while`문
```c
#include <stdio.h>

int main() {
    int i = 0;
    do {
        printf("%d\n", i);
        i++;
    } while (i < 5);
    return 0;
}
```

### 5. **함수 (Function)**
C언어에서는 함수가 기본적인 코드 블록입니다. 함수를 정의하고 호출할 수 있습니다.

- 함수 정의 예시:
```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 4);
    printf("결과는: %d\n", result);
    return 0;
}
```

### 6. **배열 (Array)**
배열은 동일한 타입의 여러 데이터를 한 번에 저장할 수 있는 자료구조입니다.

```c
#include <stdio.h>

int main() {
    int arr[5] = {1, 2, 3, 4, 5};
    printf("첫 번째 원소: %d\n", arr[0]);
    return 0;
}
```

### 7. **포인터 (Pointer)**
포인터는 변수의 메모리 주소를 저장하는 변수입니다.

```c
#include <stdio.h>

int main() {
    int num = 10;
    int *ptr = &num;   // 포인터 변수에 num의 주소 저장
    printf("num의 값: %d\n", *ptr);  // 포인터를 통해 값 접근
    return 0;
}
```

### 8. **구조체 (Struct)**
구조체는 서로 다른 타입의 데이터를 하나로 묶어서 관리할 수 있는 자료형입니다.

```c
#include <stdio.h>

struct Person {
    char name[20];
    int age;
};

int main() {
    struct Person p1 = {"홍길동", 25};
    printf("이름: %s, 나이: %d\n", p1.name, p1.age);
    return 0;
}
```

### 9. **파일 입출력**
파일을 열고 데이터를 읽거나 쓸 수 있습니다.

- 파일 열기: `fopen()`
- 파일 읽기: `fscanf()`, `fgets()`
- 파일 쓰기: `fprintf()`

```c
#include <stdio.h>

int main() {
    FILE *file = fopen("test.txt", "w");
    if (file) {
        fprintf(file, "Hello, C language!");
        fclose(file);
    }
    return 0;
}
```

### 10. **메모리 할당 (동적 메모리 할당)**
동적 메모리 할당을 위해 `malloc()`, `calloc()`, `free()` 등을 사용할 수 있습니다.

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *arr = (int*)malloc(5 * sizeof(int));  // 5개의 int 배열을 동적 할당
    if (arr == NULL) {
        printf("메모리 할당 실패\n");
        return 1;
    }
    for (int i = 0; i < 5; i++) {
        arr[i] = i;
    }
    for (int i = 0; i < 5; i++) {
        printf("%d ", arr[i]);
    }
    free(arr);  // 동적 메모리 해제
    return 0;
}
```

---

이렇게 C언어의 주요 문법들을 간략히 정리해봤습니다. 각 문법을 실습하며 익히는 것이 중요하니 예제들을 실행해 보세요!