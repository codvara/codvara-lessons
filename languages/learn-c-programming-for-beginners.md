<!-- تعلم لغة C من الصفر: المؤشرات والمصفوفات ومشروع تقرير درجات — https://codvara.blogspot.com/2026/07/learn-c-programming-for-beginners.html -->

**install.sh**
```bash
sudo apt install build-essential
```

**version.sh**
```bash
gcc --version
```

**hello.c**
```c
<span class="c">#include <stdio.h>

<span class="k">int
    <span class="k">printf
    <span class="k">printf
    <span class="k">return
}
```

**build.sh**
```bash
gcc -Wall -o hello hello.c
./hello
```

**vars.c**
```c
<span class="c">#include <stdio.h>

<span class="k">int
    <span class="k">int
    <span class="k">float
    <span class="k">char

    <span class="k">printf
    <span class="k">printf
    <span class="k">printf
    <span class="k">printf

    <span class="k">return
}
```

**scanf.c**
```c
<span class="c">#include <stdio.h>

<span class="k">int
    <span class="k">int
    <span class="k">printf

    <span class="k">if
        <span class="k">printf
    } <span class="k">else
        <span class="k">printf
    }

    <span class="k">return
}
```

**consts.c**
```c
<span class="c">#include <stdio.h>

<span class="c">#define MAX_SCORE 100
<span class="k">const

<span class="k">int
    <span class="k">int

    <span class="k">printf
    <span class="k">printf
    <span class="k">printf

    <span class="k">return
}
```

**conditions.c**
```c
<span class="c">#include <stdio.h>

<span class="k">int
    <span class="k">int

    <span class="k">if
        <span class="k">printf
    } <span class="k">else
        <span class="k">printf
    } <span class="k">else
        <span class="k">printf
    } <span class="k">else
        <span class="k">printf
    }

    <span class="k">return
}
```

**loops.c**
```c
<span class="c">#include <stdio.h>

<span class="k">int
    <span class="k">for
        <span class="k">printf
    }
    <span class="k">return
}
```

**arrays.c**
```c
<span class="c">#include <stdio.h>

<span class="k">int
    <span class="k">int
    <span class="k">int

    <span class="k">for
        sum += numbers[i];
    }

    <span class="k">printf
    <span class="k">printf

    <span class="k">return
}
```

**strings.c**
```c
<span class="c">#include <stdio.h>
<span class="c">#include <string.h>

<span class="k">int
    <span class="k">char

    <span class="k">printf
    <span class="k">printf
    <span class="k">printf

    <span class="k">return
}
```

**functions.c**
```c
<span class="c">#include <stdio.h>

<span class="k">int
    <span class="k">return
}

<span class="k">int
    <span class="k">printf
    <span class="k">printf
    <span class="k">return
}
```

**swap_by_value.c**
```c
<span class="c">#include <stdio.h>

<span class="k">void
    n = n + <span class="n">1
}

<span class="k">void
    *n = *n + <span class="n">1
}

<span class="k">int
    <span class="k">int

    <span class="f">addOne
    <span class="k">printf

    <span class="f">addOnePointer
    <span class="k">printf

    <span class="k">return
}
```

**pointers.c**
```c
<span class="c">#include <stdio.h>

<span class="k">int
    <span class="k">int
    <span class="k">int

    <span class="k">printf
    <span class="k">printf
    <span class="k">printf

    *pointer = <span class="n">100
    <span class="k">printf

    <span class="k">return
}
```

**project.c**
```c
<span class="c">#include <stdio.h>

<span class="k">float
    <span class="k">int
    <span class="k">for
        sum += scores[i];
    }
    <span class="k">return
}

<span class="k">int
    <span class="k">int
    <span class="k">int

    <span class="k">for
        <span class="k">printf
    }

    <span class="k">printf
    <span class="k">return
}
```

**crash.c**
```c
<span class="k">int
<span class="k">printf
```

**ans1.c**
```c
<span class="c">#include <stdio.h>

<span class="k">int
    <span class="k">for
        <span class="k">if
            <span class="k">printf
        } <span class="k">else
            <span class="k">printf
        }
    }
    <span class="k">return
}
```

**ans2.c**
```c
<span class="c">#include <stdio.h>

<span class="k">int
    <span class="k">int
    <span class="k">int
    <span class="k">int

    <span class="k">for
        <span class="k">if
            biggest = values[i];
        }
    }

    <span class="k">printf
    <span class="k">return
}
```

**ans3.c**
```c
<span class="c">#include <stdio.h>

<span class="k">int
    <span class="k">return
}

<span class="k">int
    <span class="k">printf
    <span class="k">printf
    <span class="k">return
}
```
