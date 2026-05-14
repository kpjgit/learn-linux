# Ch1. 커스텀 시스템 콜, `copy_from_user`, 그리고 char device + ioctl 이식

## 개요

이번 장에서는 커널 내부로 유저 데이터를 전달하는 가장 단순한 실습을 출발점으로 삼았다.

처음에는 커널 소스에 **커스텀 시스템 콜**을 직접 추가했다. 유저 프로그램에서 문자열 포인터와 길이를 넘기면, 커널이 `copy_from_user()`로 해당 문자열을 커널 버퍼에 복사한 뒤 `printk()`로 출력하고, `dmesg`에서 결과를 확인하는 방식이다.

그 다음에는 이 실습에서 사용한 `copy_from_user()`가 내부적으로 어떤 경로를 따라가는지 추적했다. 특히 x86-64 기준으로 `include/linux/uaccess.h`에서 시작해 `arch/x86/include/asm/uaccess_64.h`의 `raw_copy_from_user()`, `copy_user_generic()`까지 내려가면서 유저 메모리를 커널이 어떻게 안전하게 읽는지 정리했다.

마지막으로, 처음 만들었던 시스템 콜을 **커널 모듈 기반 char device + ioctl 구조**로 다시 이식했다. 시스템 콜 방식은 커널 전체 재빌드와 부팅이 필요하지만, 커널 모듈은 `insmod`/`rmmod`로 반복 실험이 가능하다. 또한 이 기능은 `read`/`write`로 데이터를 주고받는 일반 데이터 스트림이라기보다 “커널에 특정 명령을 전달하고 로그를 남기는 제어 동작”에 가깝기 때문에, 실제 드라이버라면 `write()`보다 `ioctl()`로 모델링하는 편이 더 자연스럽다고 보았다.

---

## 1. 커스텀 시스템 콜 추가

### 목표

처음 구현한 시스템 콜의 목표는 매우 단순했다.

> 유저 프로그램이 문자열 포인터와 길이를 넘기면, 커널이 해당 문자열을 복사해서 `printk()`로 출력한다.

이 실습의 목적은 문자열 출력 자체가 아니라, 다음 흐름을 직접 확인하는 것이다.

```text
user program
    -> syscall(number, user_pointer, length)
        -> kernel syscall entry
            -> sys_echo_user_string_syscall()
                -> copy_from_user()
                    -> printk()
                        -> dmesg
```

---

## 1.1 시스템 콜 번호 등록

x86-64 기준 시스템 콜 테이블은 다음 파일에 있다.

```text
arch/x86/entry/syscalls/syscall_64.tbl
```

테이블 끝에 다음 항목을 추가했다.

```text
548 common echo_user_string_syscall sys_echo_user_string_syscall
```

각 필드의 의미는 다음과 같다.

| 필드 | 의미 |
| --- | --- |
| `548` | 새로 할당한 시스템 콜 번호 |
| `common` | x86-64 공용 ABI 항목 |
| `echo_user_string_syscall` | 유저 입장에서 보이는 시스템 콜 이름 |
| `sys_echo_user_string_syscall` | 커널 내부에서 연결될 실제 함수 이름 |

여기서 중요한 점은, 시스템 콜은 단순히 C 함수를 하나 추가한다고 자동으로 노출되지 않는다는 것이다. 유저 공간에서 `syscall(548, ...)`로 들어온 요청이 어떤 커널 함수로 연결될지 알려면, 아키텍처별 syscall table에 번호와 심볼을 등록해야 한다.

---

## 1.2 시스템 콜 함수 선언

커널이 시스템 콜 함수를 인식할 수 있도록 다음 헤더에 선언을 추가한다.

```text
include/linux/syscalls.h
```

예시는 다음과 같다.

```c
asmlinkage long sys_echo_user_string_syscall(const char __user *ubuf, size_t len);
```

`asmlinkage`는 시스템 콜 진입 경로에서 인자를 일반 C 호출 규약이 아니라 아키텍처별 syscall ABI에 맞춰 받는다는 의미로 이해하면 된다. 시스템 콜 구현 자체는 뒤에서 `SYSCALL_DEFINE2()` 매크로로 작성할 수 있지만, 전체 커널 소스에서 심볼을 명시적으로 알 수 있도록 선언도 맞춰 둔다.

---

## 1.3 시스템 콜 구현

실제 구현은 별도 디렉토리를 만들어 넣는 방식으로 정리했다.

예시 경로:

```text
kernel/echo_user/
```

예시 파일:

```text
kernel/echo_user/echo_user_syscall.c
```

구현 코드는 다음과 같은 형태다.

```c
// kernel/echo_user/echo_user_syscall.c

#include <linux/kernel.h>
#include <linux/syscalls.h>
#include <linux/uaccess.h>
#include <linux/errno.h>

#define ECHO_USER_MAX 128

SYSCALL_DEFINE2(echo_user_string_syscall,
                const char __user *, ubuf,
                size_t, len)
{
    char kbuf[ECHO_USER_MAX + 1];
    size_t copy_len;
    unsigned long not_copied;

    if (!ubuf)
        return -EINVAL;

    copy_len = min_t(size_t, len, ECHO_USER_MAX);

    not_copied = copy_from_user(kbuf, ubuf, copy_len);
    if (not_copied)
        return -EFAULT;

    kbuf[copy_len] = '\0';

    printk(KERN_INFO "echo_user_string_syscall: user says: %s\n", kbuf);

    return 0;
}
```

여기서 핵심은 유저 포인터를 직접 역참조하지 않는다는 점이다.

```c
// 잘못된 접근 예시
printk("%s\n", ubuf);
```

이런 식으로 유저 포인터를 커널에서 그대로 문자열처럼 다루면 안 된다. 유저 주소는 커널 입장에서 신뢰할 수 없는 주소이며, 잘못된 주소일 수도 있고, 접근 도중 page fault가 날 수도 있다. 따라서 반드시 `copy_from_user()` 같은 uaccess 계열 함수를 통해 커널 버퍼로 안전하게 복사한 뒤 사용해야 한다.

또한 문자열을 출력하기 위해 `kbuf[copy_len] = '\0';`를 명시적으로 넣었다. 유저가 넘긴 `len`만큼 복사한다고 해서 문자열이 널 종료되어 있다는 보장은 없기 때문이다.

---

## 1.4 빌드 대상에 포함

새 디렉토리를 만들었다면 해당 코드가 커널 빌드에 포함되도록 Makefile을 수정해야 한다.

먼저 하위 디렉토리 Makefile을 만든다.

```makefile
# kernel/echo_user/Makefile

obj-y := echo_user_syscall.o
```

그 다음 상위 Makefile에서 해당 디렉토리를 빌드 대상에 포함한다. 예를 들어 `kernel/Makefile`에 다음을 추가할 수 있다.

```makefile
obj-y += echo_user/
```

또는 실습 당시 메모처럼 루트 Makefile의 `core-y` 계열에 디렉토리를 추가하는 방식도 가능하다.

```makefile
core-y += kernel/echo_user/
```

다만 커널 트리 구조상 새 코드를 어느 계층에 넣느냐에 따라 적절한 Makefile 위치가 달라질 수 있다. 학습용 실습에서는 “내가 추가한 `.c` 파일이 실제로 vmlinux 빌드에 포함되는가”를 확인하는 것이 핵심이다.

---

## 1.5 커널 재빌드 및 부팅

시스템 콜 테이블과 커널 본문이 바뀌었으므로 커널을 다시 빌드해야 한다.

```bash
make -j"$(nproc)"
sudo make modules_install
sudo make install
sudo update-initramfs -c -k 6.8.12
sudo update-grub
```

이후 새 커널로 부팅한 뒤 `uname -r`로 원하는 커널 버전이 올라왔는지 확인한다.

```bash
uname -r
```

시스템 콜 추가는 커널 ABI에 직접 손을 대는 작업이기 때문에, 단순 모듈 재로드로는 반영되지 않는다. 반드시 새 커널 이미지가 빌드되고, 설치되고, GRUB에서 선택되어 부팅되어야 한다.

---

## 1.6 유저 프로그램에서 시스템 콜 호출

유저 공간에서는 glibc가 이 커스텀 시스템 콜을 모른다. 따라서 `syscall()` 함수를 사용해 번호를 직접 넣어 호출한다.

```c
// user_echo_syscall_test.c

#define _GNU_SOURCE
#include <unistd.h>
#include <sys/syscall.h>
#include <stdio.h>
#include <string.h>
#include <errno.h>

#define SYS_echo_user_string_syscall 548

int main(void)
{
    const char *msg = "hello from user space";
    long ret;

    ret = syscall(SYS_echo_user_string_syscall, msg, strlen(msg));

    if (ret < 0) {
        perror("syscall");
        return 1;
    }

    printf("syscall success\n");
    return 0;
}
```

빌드 및 실행:

```bash
gcc -Wall -Wextra -O2 -o user_echo_syscall_test user_echo_syscall_test.c
./user_echo_syscall_test
```

커널 로그 확인:

```bash
dmesg | tail
```

기대하는 로그는 다음과 비슷하다.

```text
echo_user_string_syscall: user says: hello from user space
```

---

## 1.7 시스템 콜 실습에서 얻은 것

이 실습은 기능 자체는 단순하지만, 커널과 유저 공간의 경계를 이해하는 데 의미가 있다.

- 유저 프로그램은 커널 함수를 직접 호출하지 않는다.
- 시스템 콜 번호와 테이블을 통해 커널 진입점이 연결된다.
- 유저 포인터는 커널에서 바로 신뢰하면 안 된다.
- 커널은 유저 데이터를 사용하기 전에 `copy_from_user()`를 통해 안전하게 커널 버퍼로 가져와야 한다.
- 커널 내부 로그는 `printk()`로 남기고, 유저는 `dmesg`로 관찰할 수 있다.

---

# 2. `copy_from_user()` 분석

## 2.1 왜 `copy_from_user()`가 필요한가

시스템 콜 구현에서 가장 중요한 부분은 이 코드다.

```c
not_copied = copy_from_user(kbuf, ubuf, copy_len);
```

커널은 특권 모드에서 실행되지만, 그렇다고 해서 유저 포인터를 아무렇게나 역참조해도 되는 것은 아니다. 유저 포인터는 다음과 같은 위험을 가진다.

- 매핑되지 않은 주소일 수 있다.
- 접근 권한이 없는 주소일 수 있다.
- 복사 도중 page fault가 발생할 수 있다.
- 악의적이거나 잘못된 길이 값으로 커널 버퍼 오버플로우를 유발할 수 있다.
- atomic context나 spinlock 보유 구간에서 fault가 발생하면 더 큰 문제가 될 수 있다.

따라서 커널은 유저 주소를 일반 포인터처럼 취급하지 않고, uaccess 계열 API를 통해 다룬다.

---

## 2.2 공통 계층: `include/linux/uaccess.h`

`copy_from_user()`는 공통 계층에서 시작한다.

```c
copy_from_user(void *to, const void __user *from, unsigned long n)
```

이 함수는 대략 다음 흐름을 가진다.

```text
copy_from_user()
    -> _copy_from_user()
        -> might_fault()
        -> instrument_copy_from_user_before()
        -> should_fail_usercopy()
        -> check_object_size()
        -> raw_copy_from_user()
        -> instrument_copy_from_user_after()
```

각 단계의 의미는 다음과 같다.

| 단계 | 역할 |
| --- | --- |
| `might_fault()` | 현재 경로에서 page fault가 발생할 수 있음을 커널 디버깅/검증 체계에 알림 |
| `instrument_copy_from_user_before()` | usercopy 전 계측 지점 |
| `should_fail_usercopy()` | fault injection / 디버깅용 실패 경로 |
| `check_object_size()` | 커널 대상 버퍼의 크기 검증. 잘못된 길이로 인한 오버플로우 방지 |
| `raw_copy_from_user()` | 실제 아키텍처별 복사 primitive |
| `instrument_copy_from_user_after()` | usercopy 후 계측 지점 |

`copy_from_user()`의 반환값은 “성공/실패 bool”이 아니라 **복사하지 못한 바이트 수**다.

```text
0        -> 전부 복사 성공
non-zero -> 일부 또는 전체 복사 실패
```

따라서 일반적으로는 다음처럼 사용한다.

```c
if (copy_from_user(kbuf, ubuf, len))
    return -EFAULT;
```

---

## 2.3 `might_fault()`의 의미

`might_fault()`는 실제로 fault를 발생시키는 함수라기보다, “이 지점에서 page fault가 발생할 수 있다”는 사실을 커널의 검증 체계에 알려주는 역할을 한다.

유저 메모리에 접근하면 해당 페이지가 아직 메모리에 없거나 접근 권한 문제가 있을 수 있다. 이때 page fault 처리 과정에서 sleep이 필요할 수도 있다.

문제는 이런 접근이 atomic context나 spinlock 보유 구간에서 일어나면 안 된다는 점이다. 따라서 `might_fault()`는 lockdep, scheduler debug, atomic context 검증 등과 연결되어, 잘못된 컨텍스트에서 usercopy가 일어나는 경우 경고를 낼 수 있다.

즉 `copy_from_user()`는 단순한 `memcpy()`가 아니다. 복사 자체보다도 “이 복사가 발생할 수 있는 컨텍스트가 안전한가”까지 함께 고려한다.

---

## 2.4 `raw_copy_from_user()`는 아키텍처별 primitive

`copy_from_user()`의 공통 계층은 어느 정도까지는 모든 아키텍처에서 공유된다. 하지만 실제 유저 주소에 접근하는 방식은 아키텍처마다 다르다.

공통 헤더는 다음과 같은 방식으로 아키텍처별 구현을 끌어온다.

```c
#include <asm/uaccess.h>
```

여기서 `<asm/uaccess.h>`는 프로젝트 루트의 `include/asm` 같은 실제 고정 경로를 의미하지 않는다. 커널 빌드 시스템이 현재 `ARCH`/`SRCARCH`에 맞게 include path를 구성하고, 그 결과 현재 아키텍처의 헤더가 선택된다.

x86 기준으로는 대략 다음 흐름이다.

```text
include/linux/uaccess.h
    -> #include <asm/uaccess.h>
        -> arch/x86/include/asm/uaccess.h
            -> CONFIG_X86_32 ?
                -> arch/x86/include/asm/uaccess_32.h
                -> arch/x86/include/asm/uaccess_64.h
```

따라서 x86-64로 빌드하고 있다면, 최종적으로 `arch/x86/include/asm/uaccess_64.h`의 구현을 보게 된다.

---

## 2.5 x86-64의 `raw_copy_from_user()`

x86-64 경로에서 `raw_copy_from_user()`는 얇은 래퍼에 가깝다.

```c
static __always_inline __must_check unsigned long
raw_copy_from_user(void *dst, const void __user *src, unsigned long size)
{
    return copy_user_generic(dst, (__force void *)src, size);
}
```

여기서 몇 가지 키워드를 정리할 수 있다.

| 키워드 | 의미 |
| --- | --- |
| `static` | C에는 C++ namespace가 없으므로 파일/번역 단위 내부 심볼로 제한해 이름 충돌을 줄임 |
| `__always_inline` | 컴파일러 판단에 맡기지 않고 가능한 한 항상 인라인하도록 유도 |
| `__must_check` | 반환값을 사용하지 않으면 경고. usercopy 실패를 무시하지 않도록 강제 |
| `__user` | sparse 등 정적 분석 도구를 위한 주소 공간 annotation |
| `__force` | annotation 변환을 강제로 수행한다는 의미의 정적 분석용 힌트 |

핵심은 `raw_copy_from_user()`가 최종적으로 `copy_user_generic()`을 호출한다는 것이다.

---

## 2.6 `copy_user_generic()` 코드

x86-64에서 보게 된 핵심 코드는 다음과 같다.

```c
static __always_inline __must_check unsigned long
copy_user_generic(void *to, const void *from, unsigned long len)
{
    stac();
    asm volatile(
        "1:\n\t"
        ALTERNATIVE("rep movsb",
                    "call rep_movs_alternative", ALT_NOT(X86_FEATURE_FSRM))
        "2:\n"
        _ASM_EXTABLE_UA(1b, 2b)
        :"+c" (len), "+D" (to), "+S" (from), ASM_CALL_CONSTRAINT
        : : "memory", "rax");
    clac();
    return len;
}
```

이 코드는 처음 보면 짧지만, 매우 많은 의미가 압축되어 있다.

---

## 2.7 `stac()` / `clac()` 구간

x86에는 SMAP(Supervisor Mode Access Prevention) 같은 보호 장치가 있다. 이는 커널 모드라고 하더라도 유저 메모리에 함부로 접근하지 못하도록 막는다.

`stac()`는 EFLAGS의 AC 비트를 세워서 유저 메모리 접근을 잠깐 허용하고, `clac()`는 다시 해당 접근을 막는다.

```text
stac()
    -> user access 허용
copy
clac()
    -> user access 차단
```

즉 커널은 유저 메모리에 접근해야 하는 아주 짧은 구간만 열어 두고, 복사가 끝나면 즉시 닫는다.

여기서 중요한 점은 `stac()`이 전역적으로 커널 전체의 보안을 풀어버리는 명령이 아니라는 것이다. AC flag는 현재 CPU 상태의 일부이며, 컨텍스트 전환 시 보존/복원되는 문맥의 일부로 다뤄진다. 따라서 이 구간은 짧게 유지되어야 하며, 일반 커널 코드가 유저 포인터를 무제한 접근하는 형태와는 다르다.

---

## 2.8 `rep movsb`와 레지스터 제약

inline assembly의 제약식은 다음과 같다.

```c
:"+c" (len), "+D" (to), "+S" (from)
```

x86-64 string instruction 관례를 기준으로 보면 다음과 같이 매핑된다.

| 제약 | 레지스터 | 의미 |
| --- | --- | --- |
| `+c` | `RCX` | 복사할 길이. 실행 후에는 남은 바이트 수 |
| `+D` | `RDI` | destination |
| `+S` | `RSI` | source |

`rep movsb`는 `RSI`에서 `RDI`로 바이트를 복사하고, `RCX`를 반복 횟수로 사용한다.

```asm
rep movsb
```

정상적으로 전체 복사가 끝나면 `RCX`는 0이 된다. 중간에 fault가 발생하면, 복사하지 못한 바이트 수가 `RCX`에 남도록 설계되어 있다. 그래서 마지막의 `return len;`은 원래 입력 길이가 아니라, asm 이후 갱신된 `RCX` 값을 반환하는 구조다.

즉 이 함수의 반환값은 다음과 같이 해석된다.

```text
return len;
    == return RCX after copy;
    == return uncopied bytes;
```

---

## 2.9 `ALTERNATIVE` 매크로

다음 부분은 일반적인 runtime `if` 분기가 아니다.

```c
ALTERNATIVE("rep movsb",
            "call rep_movs_alternative", ALT_NOT(X86_FEATURE_FSRM))
```

`ALTERNATIVE`는 x86 커널에서 사용하는 부팅 시점 코드 패치 메커니즘이다. 커널은 부팅 중 CPU feature를 확인하고, 특정 명령어 시퀀스를 더 적합한 코드로 바꿀 수 있다.

여기서는 다음 의미다.

```text
CPU가 X86_FEATURE_FSRM을 지원한다
    -> rep movsb 사용

CPU가 X86_FEATURE_FSRM을 지원하지 않는다
    -> call rep_movs_alternative 사용
```

`FSRM`은 Fast Short REP MOVS 기능이다. 이 기능이 있는 CPU에서는 짧은 복사에서도 `rep movsb`가 충분히 빠르므로 그대로 사용한다. 없는 CPU에서는 `arch/x86/lib/copy_user_64.S`의 `rep_movs_alternative` 경로로 넘어가 size별로 더 세밀한 복사 루틴을 사용한다.

중요한 점은 이 선택이 C 코드의 `if`처럼 매번 실행 중 분기되는 것이 아니라, 부팅 과정에서 CPU feature에 맞게 코드가 패치된다는 것이다.

---

## 2.10 `_ASM_EXTABLE_UA(1b, 2b)`의 의미

가장 중요한 부분 중 하나는 다음 매크로다.

```c
_ASM_EXTABLE_UA(1b, 2b)
```

이는 exception table entry를 만든다.

```text
1번 레이블 근처에서 fault가 발생하면
    -> 커널을 죽이지 않고
    -> 2번 레이블로 복구한다
```

`copy_user_generic()`의 어셈블리 구조는 다음과 비슷하게 볼 수 있다.

```asm
stac
1:
    rep movsb
2:
    ; fault recovery target
clac
return rcx
```

유저 메모리를 읽는 도중 page fault가 발생할 수 있다. 일반적인 커널 내부 포인터 접근에서 이런 fault가 나면 심각한 커널 오류가 될 수 있지만, usercopy 경로에서는 이것이 예상 가능한 실패다.

따라서 exception table은 faulting instruction address와 fixup address를 연결해 둔다. fault가 발생하면 커널의 exception 처리 경로가 이 테이블을 확인하고, 해당 fault가 복구 가능한 uaccess fault인지 판단한 뒤 fixup 위치로 흐름을 돌린다.

그 결과 상위 함수는 “커널이 죽었다”가 아니라 “몇 바이트를 복사하지 못했다”라는 반환값으로 실패를 처리할 수 있다.

이 구조가 `copy_from_user()`의 핵심이다.

```text
유저 주소 접근 중 fault 발생
    -> exception
        -> exception table lookup
            -> fixup address로 이동
                -> 남은 바이트 수 반환
                    -> copy_from_user()가 non-zero 반환
                        -> syscall/ioctl에서 -EFAULT 반환
```

---

## 2.11 `copy_from_user()` 분석 정리

이번 분석에서 얻은 핵심은 다음과 같다.

### 첫째, `copy_from_user()`는 단순 `memcpy()`가 아니다

겉으로는 유저 주소에서 커널 버퍼로 복사하는 함수처럼 보이지만, 내부적으로는 다음 요소가 함께 들어간다.

- fault 가능성 표시
- object size 검증
- instrumentation
- fault injection
- 아키텍처별 user access primitive
- SMAP 우회 구간 제어
- exception table 기반 복구

### 둘째, 커널은 유저 주소 접근을 “짧게 열고 바로 닫는다”

x86-64에서는 `stac()`과 `clac()` 사이에 실제 복사가 들어간다. 이는 커널 모드에서도 유저 주소 접근을 기본적으로 제한하고, 필요한 순간에만 최소한으로 허용하는 구조다.

### 셋째, 실패는 예외가 아니라 반환값으로 모델링된다

usercopy 중 page fault는 충분히 일어날 수 있는 상황이다. 커널은 이를 panic으로 처리하지 않고, exception table을 통해 복구한 뒤 복사하지 못한 바이트 수로 상위에 전달한다.

### 넷째, 아키텍처별 구현은 kbuild include path를 통해 선택된다

`include/linux/uaccess.h`의 `<asm/uaccess.h>`는 고정된 디렉토리가 아니라, 현재 빌드 아키텍처에 따라 해석된다. 따라서 x86-64에서는 `arch/x86/include/asm/uaccess_64.h` 경로를 보게 된다.

---

# 3. 시스템 콜 실습을 커널 모듈 + char device + ioctl로 이식

## 3.1 왜 모듈로 다시 구현하는가

처음에는 시스템 콜을 직접 추가했다. 이 방식은 커널 진입 경로를 이해하기에 좋지만, 실험 반복에는 불편하다.

시스템 콜 추가 방식의 특징은 다음과 같다.

- syscall table 수정 필요
- 커널 헤더 수정 필요
- 커널 본문에 코드 추가 필요
- 전체 커널 재빌드 필요
- 새 커널 설치 및 부팅 필요
- 번호 충돌 가능성 고려 필요

반면 커널 모듈 방식은 다음 장점이 있다.

- 커널 전체 재빌드 없이 실험 가능
- `insmod`/`rmmod`로 반복 테스트 가능
- `/dev` 노드를 통해 유저 프로그램과 통신 가능
- 실제 디바이스 드라이버 구조에 더 가깝게 확장 가능

따라서 같은 기능을 char device + ioctl 구조로 다시 구현해 보았다.

---

## 3.2 왜 `write()`가 아니라 `ioctl()`인가

이번 기능은 본질적으로 “문자열을 커널에 전달해서 로그로 남기는 것”이다. 표면적으로는 문자열을 넘기므로 `write()`로도 구현할 수 있다.

예를 들어 다음 흐름도 가능하다.

```text
echo "hello" > /dev/echo_user
    -> driver.write()
        -> copy_from_user()
            -> printk()
```

하지만 실제 드라이버 설계 관점에서 보면, 이 기능은 데이터 스트림 처리라기보다 **장치에 특정 제어 명령을 내리는 동작**에 가깝다.

`write()`는 보통 장치의 주 데이터 경로에 대응한다.

- UART에 데이터 전송
- 블록/문자 장치에 데이터 기록
- 디바이스가 소비할 payload 전달
- 일반 파일처럼 byte stream 처리

반면 `ioctl()`은 보통 장치 제어, 설정, 진단, 특수 명령에 대응한다.

- 장치 모드 변경
- 설정값 전달
- 상태 질의
- 디버그/진단 명령
- 일반 read/write로 표현하기 어려운 명령형 인터페이스

이번 실습의 “문자열을 받아 커널 로그로 남기는 동작”은 실제 하드웨어 데이터 경로라기보다 디버그/진단 명령에 가깝다. 따라서 학습용 예제에서는 `write()`로도 가능하지만, 실제 드라이버 구조를 의식한다면 `ioctl()`로 구현하는 편이 더 명시적이라고 보았다.

---

## 3.3 ioctl 인터페이스 정의

먼저 유저 프로그램과 커널 모듈이 공유할 ioctl 번호와 구조체를 정의한다.

```c
// echo_ioctl.h

#ifndef ECHO_IOCTL_H
#define ECHO_IOCTL_H

#include <linux/ioctl.h>
#include <stdint.h>

#define ECHO_IOCTL_MAGIC 'E'
#define ECHO_IOCTL_MAX   128

struct echo_ioctl_req {
    uint64_t user_ptr;
    uint64_t len;
};

#define ECHO_IOCTL_PRINT _IOW(ECHO_IOCTL_MAGIC, 1, struct echo_ioctl_req)

#endif
```

여기서 `user_ptr`를 `uint64_t`로 둔 이유는 유저 공간 포인터 값을 ioctl 구조체에 담아 커널로 넘기기 위해서다. 64비트 환경을 기준으로 포인터 크기에 맞춰 표현했다.

실제 드라이버에서 32비트 유저 프로그램과 64비트 커널의 compat ioctl까지 고려한다면 더 정교한 처리가 필요하다. 하지만 이번 실습은 x86-64 커널과 64비트 유저 프로그램을 기준으로 한다.

---

## 3.4 커널 모듈 구현

아래 코드는 misc device를 사용한 char device 예시다. 전통적인 `register_chrdev_region()`, `cdev_init()`, `device_create()` 흐름보다 간단하게 `/dev/echo_user`를 만들 수 있어, 이번 실습에는 misc device가 적합하다.

```c
// echo_ioctl_dev.c

#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/miscdevice.h>
#include <linux/fs.h>
#include <linux/uaccess.h>
#include <linux/errno.h>
#include <linux/types.h>

#define ECHO_IOCTL_MAGIC 'E'
#define ECHO_IOCTL_MAX   128

struct echo_ioctl_req {
    __u64 user_ptr;
    __u64 len;
};

#define ECHO_IOCTL_PRINT _IOW(ECHO_IOCTL_MAGIC, 1, struct echo_ioctl_req)

static long echo_ioctl(struct file *file, unsigned int cmd, unsigned long arg)
{
    struct echo_ioctl_req req;
    char kbuf[ECHO_IOCTL_MAX + 1];
    size_t copy_len;
    const char __user *user_msg;
    unsigned long not_copied;

    switch (cmd) {
    case ECHO_IOCTL_PRINT:
        if (copy_from_user(&req,
                           (const void __user *)arg,
                           sizeof(req))) {
            return -EFAULT;
        }

        if (!req.user_ptr)
            return -EINVAL;

        copy_len = min_t(size_t, req.len, ECHO_IOCTL_MAX);
        user_msg = (const char __user *)(uintptr_t)req.user_ptr;

        not_copied = copy_from_user(kbuf, user_msg, copy_len);
        if (not_copied)
            return -EFAULT;

        kbuf[copy_len] = '\0';

        printk(KERN_INFO "echo_ioctl_dev: user says: %s\n", kbuf);
        return 0;

    default:
        return -ENOTTY;
    }
}

static const struct file_operations echo_fops = {
    .owner           = THIS_MODULE,
    .unlocked_ioctl  = echo_ioctl,
};

static struct miscdevice echo_miscdev = {
    .minor = MISC_DYNAMIC_MINOR,
    .name  = "echo_user",
    .fops  = &echo_fops,
    .mode  = 0666,
};

static int __init echo_init(void)
{
    int ret;

    ret = misc_register(&echo_miscdev);
    if (ret) {
        pr_err("echo_ioctl_dev: misc_register failed: %d\n", ret);
        return ret;
    }

    pr_info("echo_ioctl_dev: loaded, device=/dev/echo_user\n");
    return 0;
}

static void __exit echo_exit(void)
{
    misc_deregister(&echo_miscdev);
    pr_info("echo_ioctl_dev: unloaded\n");
}

module_init(echo_init);
module_exit(echo_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("kernel note");
MODULE_DESCRIPTION("echo user string through ioctl and copy_from_user");
```

여기서는 `copy_from_user()`가 두 번 등장한다.

첫 번째는 ioctl 요청 구조체 자체를 가져오는 복사다.

```c
copy_from_user(&req, (const void __user *)arg, sizeof(req))
```

두 번째는 요청 구조체 안에 담긴 유저 문자열 포인터에서 실제 문자열을 가져오는 복사다.

```c
copy_from_user(kbuf, user_msg, copy_len)
```

즉 흐름은 다음과 같다.

```text
user ioctl(fd, ECHO_IOCTL_PRINT, &req)
    -> kernel echo_ioctl()
        -> copy_from_user(&req, arg, sizeof(req))
            -> req.user_ptr 확인
                -> copy_from_user(kbuf, req.user_ptr, len)
                    -> printk()
```

이 구조는 처음의 시스템 콜과 같은 핵심 아이디어를 유지한다.

```text
유저 포인터를 커널이 직접 역참조하지 않고,
copy_from_user()를 통해 커널 버퍼로 가져온 뒤 사용한다.
```

---

## 3.5 모듈 Makefile

모듈 빌드를 위한 Makefile은 다음과 같다.

```makefile
# Makefile

obj-m += echo_ioctl_dev.o

KDIR ?= /lib/modules/$(shell uname -r)/build
PWD  := $(shell pwd)

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
```

빌드:

```bash
make
```

로드:

```bash
sudo insmod echo_ioctl_dev.ko
```

확인:

```bash
ls -l /dev/echo_user
dmesg | tail
```

언로드:

```bash
sudo rmmod echo_ioctl_dev
```

---

## 3.6 유저 프로그램에서 ioctl 호출

유저 프로그램은 `/dev/echo_user`를 열고, 문자열 포인터와 길이를 구조체에 담아 ioctl로 전달한다.

```c
// user_ioctl_test.c

#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/ioctl.h>
#include <errno.h>

#define ECHO_IOCTL_MAGIC 'E'
#define ECHO_IOCTL_MAX   128

struct echo_ioctl_req {
    uint64_t user_ptr;
    uint64_t len;
};

#define ECHO_IOCTL_PRINT _IOW(ECHO_IOCTL_MAGIC, 1, struct echo_ioctl_req)

int main(void)
{
    int fd;
    const char *msg = "hello from ioctl user";
    struct echo_ioctl_req req;
    int ret;

    fd = open("/dev/echo_user", O_RDWR);
    if (fd < 0) {
        perror("open");
        return 1;
    }

    req.user_ptr = (uint64_t)(uintptr_t)msg;
    req.len = strlen(msg);

    ret = ioctl(fd, ECHO_IOCTL_PRINT, &req);
    if (ret < 0) {
        perror("ioctl");
        close(fd);
        return 1;
    }

    printf("ioctl success\n");

    close(fd);
    return 0;
}
```

빌드:

```bash
gcc -Wall -Wextra -O2 -o user_ioctl_test user_ioctl_test.c
```

실행:

```bash
./user_ioctl_test
```

로그 확인:

```bash
dmesg | tail
```

기대 결과:

```text
echo_ioctl_dev: user says: hello from ioctl user
```

---

## 3.7 시스템 콜 방식과 모듈 방식 비교

| 항목 | 커스텀 시스템 콜 | char device + ioctl |
| --- | --- | --- |
| 커널 전체 재빌드 | 필요 | 불필요 |
| 재부팅 | 필요 | 보통 불필요 |
| 실험 반복성 | 낮음 | 높음 |
| ABI 영향 | 시스템 콜 번호 추가 | `/dev` 파일과 ioctl 명령 추가 |
| 접근 방식 | `syscall(number, ...)` | `open()` + `ioctl()` |
| 실제 드라이버 구조와의 유사성 | 낮음 | 높음 |
| 학습 포인트 | syscall table, 커널 진입점 | file_operations, char device, ioctl |

두 방식은 목적이 다르다.

시스템 콜 방식은 커널 ABI에 직접 새 진입점을 추가하는 경험을 준다. 반면 char device + ioctl 방식은 실제 드라이버가 유저 공간과 통신하는 방식에 더 가깝다.

이번 실습에서는 먼저 시스템 콜로 가장 낮은 수준의 진입점을 확인하고, 이후 같은 기능을 드라이버 인터페이스로 옮겨 보면서 커널 기능을 더 현실적인 형태로 감싸는 흐름을 경험했다.

---

## 3.8 `write()`로 구현할 경우와의 비교

같은 기능을 `write()`로 만들면 다음처럼 단순해질 수 있다.

```c
static ssize_t echo_write(struct file *file,
                          const char __user *buf,
                          size_t len,
                          loff_t *ppos)
{
    char kbuf[ECHO_IOCTL_MAX + 1];
    size_t copy_len = min_t(size_t, len, ECHO_IOCTL_MAX);

    if (copy_from_user(kbuf, buf, copy_len))
        return -EFAULT;

    kbuf[copy_len] = '\0';
    printk(KERN_INFO "echo_write: user says: %s\n", kbuf);

    return copy_len;
}
```

그리고 유저는 다음처럼 사용할 수 있다.

```bash
echo "hello" > /dev/echo_user
```

이 방식도 학습용으로는 충분히 좋다. 하지만 실제 드라이버에서 `write()`는 보통 장치가 소비할 주 데이터 경로를 의미한다. 반면 이번 기능은 장치에 기록할 데이터 스트림이라기보다 “커널 로그로 남겨라”라는 디버그/제어 명령에 가깝다.

따라서 이번 문서에서는 `write()`를 구현하지 않고, `ioctl()`만 등록했다. 이 선택은 다음 의미를 갖는다.

```text
이 드라이버는 read/write 데이터 스트림 장치가 아니라,
특정 명령을 받아 커널 내부 동작을 수행하는 제어 인터페이스이다.
```

실제 장치 드라이버라면 다음처럼 역할을 나누는 편이 더 자연스럽다.

- `read()`  
  장치에서 유저로 데이터 전달
- `write()`  
  유저가 장치의 주 데이터 경로에 데이터 전달
- `ioctl()`  
  장치 설정, 모드 변경, 진단 명령, 특수 제어 명령

따라서 단순 문자열 출력 예제라면 `write()`가 더 짧지만, **로깅/진단/제어 명령이라는 의미를 명확히 하기 위해 `ioctl()`을 선택했다.**

---

# 4. 전체 흐름 정리

이번 장의 흐름은 다음과 같다.

```text
1단계: 커스텀 시스템 콜
    user syscall(548, ptr, len)
        -> sys_echo_user_string_syscall()
            -> copy_from_user()
                -> printk()

2단계: copy_from_user 내부 분석
    copy_from_user()
        -> _copy_from_user()
            -> raw_copy_from_user()
                -> x86-64 copy_user_generic()
                    -> stac
                    -> rep movsb or rep_movs_alternative
                    -> exception table fixup
                    -> clac

3단계: char device + ioctl 이식
    open("/dev/echo_user")
        -> ioctl(fd, ECHO_IOCTL_PRINT, &req)
            -> echo_ioctl()
                -> copy_from_user(&req, arg, sizeof(req))
                -> copy_from_user(kbuf, req.user_ptr, len)
                    -> printk()
```

처음에는 커널 전체에 시스템 콜을 직접 추가했다. 그 과정에서 유저 포인터를 커널이 어떻게 받아야 하는지 자연스럽게 `copy_from_user()`로 이어졌다. 그리고 `copy_from_user()`를 따라 내려가며, 이 함수가 단순 복사가 아니라 아키텍처별 보호 장치, fault handling, exception table과 연결된다는 점을 확인했다.

마지막으로 같은 기능을 커널 모듈과 char device로 옮기면서, 실제 드라이버 인터페이스에서는 시스템 콜을 새로 추가하기보다 `/dev` 파일과 `file_operations`를 통해 유저 공간과 통신하는 방식이 더 일반적이라는 점을 확인했다.

---

# 5. 회고

이번 실습에서 가장 크게 느낀 점은, 커널과 유저 공간의 경계가 단순한 함수 호출 경계가 아니라는 것이다.

유저 프로그램 입장에서는 문자열 포인터 하나를 넘겼을 뿐이다. 하지만 커널 입장에서는 그 포인터가 신뢰할 수 있는지, 접근 가능한지, 복사 도중 fault가 발생하면 어떻게 복구할지, 현재 컨텍스트에서 fault가 허용되는지까지 모두 고려해야 한다.

`copy_from_user()`는 이런 고민이 압축된 함수였다. 겉으로는 `memcpy()`처럼 보이지만, 내부적으로는 다음 요소가 함께 움직인다.

- 유저 주소 annotation
- object size 검증
- page fault 가능성 고려
- SMAP 보호 구간 제어
- CPU feature 기반 복사 루틴 선택
- exception table 기반 fault recovery
- 복사하지 못한 바이트 수 반환

또한 시스템 콜과 ioctl을 비교하면서, 커널 기능을 유저에게 노출하는 방식도 목적에 따라 달라져야 한다는 점을 배웠다.

- 커널 ABI 자체를 확장하려면 시스템 콜
- 특정 장치/드라이버의 제어 인터페이스라면 ioctl
- 데이터 스트림이라면 read/write

이번 장은 단순히 “시스템 콜 하나 추가했다”가 아니라, 유저 포인터가 커널 내부로 들어오는 과정을 따라가고, 그 기능을 다시 드라이버 인터페이스로 재구성해 본 실습이었다.
