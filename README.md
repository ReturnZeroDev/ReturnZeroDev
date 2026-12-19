<div align="center">

# `-> return 0;`

**Systems Architect | Low-Level C & Unix Specialist**

> *"When the code compiles, I ride."*

<br />

<a href="https://www.youtube.com/@ReturnZeroDev"><img src="https://img.shields.io/badge/youtube-return%20zero-040405?style=flat-square&logo=youtube&logoColor=B8C0CC&labelColor=1C2026" alt="return zero" /></a>
&nbsp;&nbsp;
<a href="https://www.youtube.com/@UndefinedBehaviourMoto"><img src="https://img.shields.io/badge/youtube-undefined%20behaviour-040405?style=flat-square&logo=youtube&logoColor=B8C0CC&labelColor=1C2026" alt="undefined behaviour" /></a>
&nbsp;&nbsp;
<a href="mailto:return.zero.dev@gmail.com"><img src="https://img.shields.io/badge/contact-return.zero.dev-040405?style=flat-square&logo=gmail&logoColor=B8C0CC&labelColor=1C2026" alt="Email" /></a>

</div>

<br />

## `// main.c`
```c
/*
 * return_zero.c - Low-level C, Unix, Linux & BSD internals.
 * Stripping away abstractions to see how machines work.
 */

#include <stdio.h>
#include <unistd.h>
#include <signal.h>

struct curriculum {
    const char *lang;
    const char *kernels;
    const char *core;
};

struct environment {
    const char *editor;
    const char *loc;
    const char *motto;
};

static void execute_escape_sequence(int sig)
{
    (void)sig;
    const char msg[] = "[SIGINT] status: WARNING — undefined behaviour detected\n";
    write(STDOUT_FILENO, msg, sizeof(msg) - 1);
}

int main(void)
{
    struct curriculum stack = {
        .lang    = "C89 / C99 / C11 / C23, POSIX Shell, ASM",
        .kernels = "Linux | FreeBSD | OpenBSD | Unix Internals",
        .core    = "Virtual Memory, IPC, Sockets, Syscalls"
    };

    struct environment env = {
        .editor  = "vim / terminal-centric",
        .loc     = "Kashmir Valley, Himalayas",
        .motto   = "Deterministic logic, bare-metal clarity"
    };

    /*
     * Systems Architect in the Himalayas.
     * Forked Child (Moto ASMR): @UndefinedBehaviourMoto
     */
    signal(SIGINT, execute_escape_sequence);
    (void)stack;
    (void)env;

    printf("Clean exit.\n");
    return 0;
}
```



## `// tech_stack.h`

<div align="center">

| **Systems & Logic** | **Environment & Tools** | 
| :---: | :---: | 
| <img src="https://img.shields.io/badge/C-040405?style=flat&logo=c&logoColor=B8C0CC"/> <img src="https://img.shields.io/badge/C%2B%2B-040405?style=flat&logo=c%2B%2B&logoColor=B8C0CC"/> <img src="https://img.shields.io/badge/KSH-040405?style=flat&logo=windowsterminal&logoColor=B8C0CC"/> | <img src="https://img.shields.io/badge/Linux-040405?style=flat&logo=linux&logoColor=B8C0CC"/> <img src="https://img.shields.io/badge/Unix-040405?style=flat&logo=openbsd&logoColor=B8C0CC"/> <img src="https://img.shields.io/badge/BSD-040405?style=flat&logo=freebsd&logoColor=B8C0CC"/> | 
| <img src="https://img.shields.io/badge/Vim-040405?style=flat&logo=vim&logoColor=B8C0CC"/> <img src="https://img.shields.io/badge/Tmux-040405?style=flat&logo=tmux&logoColor=B8C0CC"/> <img src="https://img.shields.io/badge/Git-040405?style=flat&logo=git&logoColor=B8C0CC"/> | <img src="https://img.shields.io/badge/GDB-040405?style=flat&logo=gnu&logoColor=B8C0CC"/> <img src="https://img.shields.io/badge/Bash-040405?style=flat&logo=gnu-bash&logoColor=B8C0CC"/> <img src="https://img.shields.io/badge/LaTeX-040405?style=flat&logo=latex&logoColor=B8C0CC"/> | 

</div>

<br />

## `// analytics.log`

<div align="center">
<img src="https://github-readme-stats.vercel.app/api?username=ReturnZeroDev&show_icons=true&hide_border=true&bg_color=040405&icon_color=B8C0CC&title_color=B8C0CC&text_color=7D8590" height="170" alt="GitHub Stats" />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=ReturnZeroDev&hide_border=true&background=040405&currStreakLabel=B8C0CC&fire=B8C0CC&ring=B8C0CC&currStreakNum=D0D7DE&sideNums=D0D7DE&sideLabels=7D8590&dates=4A5058" height="170" alt="GitHub Streak" />
</div>

<br />

## `// escape_sequence.sh`

```sh
#!/bin/sh
# kernel: kashmir-valley v2.0-dark-matter (350cc)
# audio:  32-bit float exhaust + binaural wind
ssh ride@dark-matter "gear --upshift"
```


> *"I write code to bring order. I ride to find chaos."*
>
> <a href="https://www.youtube.com/@UndefinedBehaviourMoto">
>   <img src="https://shields.io/badge/%3Eub%20%7C%20undefined%20behaviour-040405?style=flat-square&logo=youtube&logoColor=B8C0CC&labelColor=1C2026" alt="undefined behaviour" />
> </a>


<br />

<div align="center">
<code>return 0;</code>
<br /><br />
    <img src="https://komarev.com/ghpvc/?username=ReturnZeroDev&style=flat-square&color=1C2026&label=VIEWS" alt="Profile Views" />
</div>
