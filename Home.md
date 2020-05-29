example:
```cpp
#include "auto_gc.h"
using namespace AutoGC;
//define your own class
class ObjTest:
   public Object{
 public:
  ObjTest(){}
  virtual void Delete()override{delete this;}//override a pure-virtual method
}

void func_use_heap(){
 Heap heap;
 ObjTest &obj = heap.New<ObjTest>();//Using new 20000 times is OK,when function end,it will be collected.
}

int main(void){
 //initialize garbage collector
 GC_Init(20);
 func_use_heap();
 //shutodown the garbage collector
 GC_Shut();
 return 0;
}
```

## <a style="color:red !important;">4</a> Steps to use GC:

1. Initialize the GC

2. create a heap (shouldn't in main function)

3. call heap.New

4. shutdown the GC