### Introduction
Following the code conventions has more importance than what people give it. A well written code might do the same as any other code in performance and capabilities but it's easier to the eyes. It's faster to understand and also to locate things in a properly written code.

Remember that you are not the only one that has to understand it, people will have to make modifications or continue where you left, so following some simple code conventions will make their life easier.

Luckily in Android Studio is very easy to do this since it has a format tool. Simply by pressing Ctrl + Alt + L (or going to Code > Reformat Code) Android Studio will indent the code automaticly. However, it won't do all the work for you, it still won't fix you [spaghetty code](https://www.youtube.com/watch?v=shoTTC3PeKg), that is something that you'll have to fix for yourself.

### Conventions
Please when writing code use the basic code conventions, these include:
* Declare the varibles at the top of blocks.
* Fragment .java files' name should ending with the word "Fragment" (ej.: AboutFragment, SendFragment).
* Fragment .xml files' name should begin with "fragment_" at the beginning (ej.: fragment_about, fragment_send).
* Leave spaces ej[.:](https://i.redd.it/9incyzjadpo01.jpg) (use: `x =  instead of: `x=). This also includes between chunks of code suck as leaving one blank between one if and another.
* Use functions when possible.
* Don't write everything in the same file. Create more .java files as necesary.
* If a line of code is too long wrap it.
* Use comments (block, single line, trailing and end-of-line comments)
* Use documentation comments (These are different to normal comments)
* Use indentation.
* Don't do [this](https://i.imgur.com/zVisRxD.jpg), it's writting more than what is necesary:
```java
if (booleanExpression) {
     return TRUE;
} else {
     return FALSE;
}
```
This should instead be written as:

`return booleanExpression;`

Please check this pdf about code conventions before starting to write anything: [http://www.oracle.com/technetwork/java/codeconventions-150003.pdf](http://www.oracle.com/technetwork/java/codeconventions-150003.pdf)

Don't be this guy.

![meme](http://m.likesuccess.com/quotes/10/459283.png)