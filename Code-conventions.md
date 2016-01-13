This page will collect all conventions for coding. That is supposed to establish a consistent style among all files.

# Names for variables
In general, all variables should be written using camel case style:
```java
thisIsAVariable
```
## Member variables in general
All member variables (except `static final` ones, see later) should start with an underscore to be distinguishable from other variables:
```java
private String _memberVariable;
```
If the a member variable stores a View (e.g. an EditText, TextView or ImageView), the variable should have a prefix that describes the type of the view in the following manner.

**TextViews:**
```java
private TextView _tvName;
```
**EditTexts:**
```java
private EditText _etName;
```
**ImageViews:**
```java
private ImageView _ivProfilePicture;
```
**Buttons:**
```java
private Button _btSubmit;
```
**LinearLayouts:**
```java
private LinearLayout _llMainLayout;
```
This also applies to all custom subclasses of Views. They will get the same prefix as their well-known View base class.

## Static final member variables
The name of a `static final` member variable has to be written in capital letters. To separate words there should be an underscore:
```java
public static final int FRAGMENT_ID = 1;
```

# Comments
Comments, either one-line or multiline comments, will always start with a capital letter:
```java
// This is a test method
public void foo() {...}
```
```java
/**
* This test method will print a test string.
*/
public void foo() {...}
```
This should also be the case for descriptions of method parameters or return values in the java doc:
```java
/**
* This method will print a text.
*
* @param text The text that will be printed
*/
public void print(String text) {...}
```