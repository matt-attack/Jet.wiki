Functions are what make things happen in a program. Every executable must have an entry point, **main** which can be defined as so:

    fun void main()
    {
    }

This is the simplest possible definition of a function in Jet. A more complex function would be this one that adds two numbers and returns the result:

    fun int add(int a, int b)
    {
        return a + b;
    }

The argument declarations are much like that of *let* statements and consist of a type followed by a variable name.