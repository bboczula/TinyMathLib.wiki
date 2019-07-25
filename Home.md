Welcome to the TinyMathLib wiki!

Treat this like a blog about this math library I started to create. The main idea behind this is that this library is suppose to be intuitive and easy to use in your side projects. I'm not concentrating about how fast it is, but rather how readable for the end user. I also want it to be as independent as possible, that's why I'll minimize the external libraries to use and contain entire library in a single header file. Besides the code, I'm including a whole bunch of unit tests to make sure that the library works correctly and to enable further development and optimizations. Since my hobby is game development, this library will focus on this area and will contain several useful functions just for that purpose.

I hope you enjoy it!

# TODO
* add Vector4 creation based on Vector3, etc., just like in HLSL
* create transformation matrices in the form of Matrix4x4

# Considerations
* Do I ever create 3x3 matrices for scale, rotation, etc? Or should it always be 4x4?
* Do I ever keep position as Vector3 or always Vector4?
  * I've seen position kepth in Vector3 and then explicitly casted to Vector4 with w = 1
  * This would require user to know that if w = 1 then it is a point, if w = 0 then it is a direction
* Do I need casting from Vector3 to Vector4?
* Do I create matrices or rather provide functions to manipulate them? (f.e. CreateRotationMatrix() or Rotate()?)
* How to fulfill One Definition Rule? Inline? Force-Inline? Define?
* Do I really need templates? Or maybe for simplicity just use floats everywhere?

# Installation
One of the key principles for this library was it to be easy to use. That imply it should also be easy to install, that's why I decided to keep it all in a single header, so you don't even need to clone it - you might as well just copy the contents and you're ready to go.

There are couple of downsides to this approach though. First and foremost is the One Definition Rule - there needs to be a way to make sure that in all of your CPP files there is only one that will contain the function definitions.

# Basic Data Types
The core of this library is five classes: Vector2, Vector3, Matrix2x2, Matrix3x3 and Matrix4x4. Since I wanted it to be very basic, I decided that it will only include those data types. The reason for that is that having matrix or vector dimension as variable would drastically increase the complexity of the library, and I really wanted to avoid that. Plus, there is really no reason to have those, since they are barely used in game development.

## Vector2
Represents a vector of two values.
* Vector2() - the default constructor, both values initialized with zeros
* Vector2(_x, _y) - explicit constructor, both values are set accordingly to the parameters
* Vector2 operator-() - vector negation, each member is multiplied by -1
* Vector2 operator*(T scalar) const - vector multiplication by scalar, however, this one only allows for "vector * scalar", not the other way around
* friend Vector2<T> operator*(T scalar, Vector2<T> vector) - another multiplication by scalar, this time to allow "scalar * vector) syntax
* Vector2 operator*(const Vector2& vector) const - multiplication by another vector of the same size
