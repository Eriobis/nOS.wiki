# nOS_Sched

[[Home|Home]]

## nOS_Init

## Definition

```c
nOS_Error nOS_Init (void);
```

### Description

Initialize kernel and system threads enabled by the configuration. It should be called as soon as possible in your application.

### Return

|Return        |Description                     |
|:-------------|:-------------------------------|
|**NOS_OK**    |Kernel initialized successfully.|
|**NOS_E_INIT**|Kernel already initialized.     |

### Notes

1. No call to other functions from the nOS API should be done before calling this function.

### Example
```c
#include "nOS.h"

void main(void)
{
    disable_interrupts();

    nOS_Init();
    // Add your specific init here

    // ...
}
```

---

## nOS_Start

## Definition

```c
nOS_Error nOS_Start (void);
```

### Description


### Return

|Return        |Description                     |
|:-------------|:-------------------------------|
|**NOS_OK**    |Kernel initialized successfully.|
|**NOS_E_INIT**|Kernel already initialized.     |

### Notes

1. No call to other functions from the nOS API should be done before calling this function.

### Example
```c
#include "nOS.h"

void main(void)
{
    disable_interrupts();

    nOS_Start();
    // Add your specific init here

    // ...
}
```

---

## nOS_Schedule

## Definition

```c
nOS_Error nOS_Schedule (void);
```

### Description


### Return

|Return        |Description                     |
|:-------------|:-------------------------------|
|**NOS_OK**    |Kernel initialized successfully.|
|**NOS_E_INIT**|Kernel already initialized.     |

### Notes

1. No call to other functions from the nOS API should be done before calling this function.

### Example
```c
#include "nOS.h"

void main(void)
{
    disable_interrupts();

    nOS_Schedule();
    // Add your specific init here

    // ...
}
```

---

## nOS_Yield

## Definition

```c
nOS_Error nOS_Yeld (void);
```

### Description


### Return

|Return        |Description                     |
|:-------------|:-------------------------------|
|**NOS_OK**    |Kernel initialized successfully.|
|**NOS_E_INIT**|Kernel already initialized.     |

### Notes

1. No call to other functions from the nOS API should be done before calling this function.

### Example
```c
#include "nOS.h"

void thread1(void)
{
    while(1){

        // Add your thread code here

        // ...
        nOS_Yeld();
    }
}
```

---

## nOS_Tick

## Definition

```c
nOS_Error nOS_Tick (void);
```

### Description


### Return

|Return        |Description                     |
|:-------------|:-------------------------------|
|**NOS_OK**    |Kernel initialized successfully.|
|**NOS_E_INIT**|Kernel already initialized.     |

### Notes

1. No call to other functions from the nOS API should be done before calling this function.

### Example
```c
#include "nOS.h"

NOS_ISR(SysTick_Handler)
{
    nOS_Tick(1);
}

```

---

## nOS_GetTickCount

## Definition

```c
nOS_Error nOS_GetTickCount (void);
```

### Description

Initialize kernel and system threads enabled by the configuration. It should be called as soon as possible in your application.

### Return

|Return        |Description                     |
|:-------------|:-------------------------------|
|**NOS_OK**    |Kernel initialized successfully.|
|**NOS_E_INIT**|Kernel already initialized.     |

### Notes

1. No call to other functions from the nOS API should be done before calling this function.

### Example
```c
#include "nOS.h"

void main(void)
{
    nOS_TickCounter counter;
    
    counter = nOS_GetTickCount();
    
}
```

---

## nOS_MsToTicks

## Definition

```c
nOS_Error nOS_MsToTicks (void);
```

### Description


### Return

|Return        |Description                     |
|:-------------|:-------------------------------|
|**NOS_OK**    |Kernel initialized successfully.|
|**NOS_E_INIT**|Kernel already initialized.     |

### Notes

1. No call to other functions from the nOS API should be done before calling this function.

### Example
```c
#include "nOS.h"

void main(void)
{

}
```

---

## nOS_Sleep

## Definition

```c
nOS_Error nOS_Sleep (void);
```

### Description

Put a thread to sleep for (x) ticks

### Return

|Return        |Description                     |
|:-------------|:-------------------------------|
|**NOS_OK**    |Kernel initialized successfully.|
|**NOS_E_INIT**|Kernel already initialized.     |

### Notes

1. No call to other functions from the nOS API should be done before calling this function.

### Example
```c
#include "nOS.h"

void thread1(void)
{
    while(1){

        // Add your thread code here

        // ...
        nOS_Sleep(30); //Sleep for 30 ticks
    }
}
```

---

## nOS_SleepMs

## Definition

```c
nOS_Error nOS_SleepMs (void);
```

### Description

Put a thread to sleep for (x) milliseconds

### Return

|Return        |Description                     |
|:-------------|:-------------------------------|
|**NOS_OK**    |Kernel initialized successfully.|
|**NOS_E_INIT**|Kernel already initialized.     |

### Notes

1. No call to other functions from the nOS API should be done before calling this function.

### Example
```c
#include "nOS.h"

void thread1(void)
{
    while(1){

        // Add your thread code here

        // ...
        nOS_Sleep(30); //Sleep for 30 ms
    }
}

```

---

## nOS_SleepUntil

## Definition

```c
nOS_Error nOS_SleepUntil (void);
```

### Description

Put a thread to sleep for (x) milliseconds

### Return

|Return        |Description                     |
|:-------------|:-------------------------------|
|**NOS_OK**    |Kernel initialized successfully.|
|**NOS_E_INIT**|Kernel already initialized.     |

### Notes

1. No call to other functions from the nOS API should be done before calling this function.

### Example
```c
#include "nOS.h"

void thread1(void)
{
    while(1){

        // Add your thread code here

        // ...
        nOS_SleepUntil(nOS_GetTickCount + 50); //Sleep until now + 50 ticks
    }
}

```

---