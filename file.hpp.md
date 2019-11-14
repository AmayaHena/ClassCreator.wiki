Basic configuration:
```cpp
/*#!Header*/

#ifndef /*#!FileName*/_HPP_
#define /*#!FileName*/_HPP_

/*#!IncludeInheritanceHpp*/

class /*#!FileName*//*#!InheritanceHpp*/ {

    public:

        /*#!ContructorMethod*/
        /*#!DestructorMethod*/

    protected:

    private:

};

#endif /* /*#!FileName*/_HPP_ */
```

---

Other configuration:
```cpp
/*#!Header*/

#pragma once

/*#!IncludeInheritanceHpp*/

class /*#!FileName*//*#!InheritanceHpp*/ {

    public:

        /*#!FileName*/();
        ~/*#!FileName*/();

    protected:

    private:

};
```

---

Other configuration:
```cpp
/*#!Header*/

#ifndef /*#!FileName*/_HPP_
#define /*#!FileName*/_HPP_

#include <iostream>

/*#!IncludeInheritanceHpp*/

class /*#!FileName*//*#!InheritanceHpp*/ {

    public:

        /*#!ContructorMethod*/
        /*#!DestructorMethod*/

    protected:

    private:

        /*#!FileName*/ &operator>>(std::string s);

};

#endif /* /*#!FileName*/_HPP_ */
```