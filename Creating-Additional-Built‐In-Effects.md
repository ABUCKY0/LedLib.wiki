## THIS PAGE IS STILL A WORK IN PROGRESS, AND IS SUBJECT TO CHANGE  
## THIS PAGE REFLECTS ADDING EFFECTS DIRECTLY INTO THE LIBRARY, NOT CREATING CUSTOM EFFECTS OUTSIDE THE LIBRARY.  
HPP  
```cpp
#pragma once

#include "LedEffect.hpp"
#include "../LedLib.hpp"
namespace LedLib
{
    class BuiltInEffect : public LedEffect
    {
    public:
        void setup(LedLib &ledLib) override;
        void update(LedLib &ledLib) override;
    };
};
```


CPP
```cpp
// Include Effect
#include "LedLib/effects/BuiltInEffect.hpp"
#include "LedLib/LedLib.hpp"
#include "main.h"
using namespace std;
namespace LedLib
{
    void BuiltInEffect::setup(LedLib &ledLib) {};
    void BuiltInEffect::update(LedLib &ledLib) {}
};
```