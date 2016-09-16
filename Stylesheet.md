#Tem Remédio Aí - Stylesheet

<a name="summary1"></a>
<a name="summary2"></a>
<a name="summary3"></a>
<a name="summary4"></a>
<a name="summary5"></a>
<a name="summary6"></a>
<a name="summary7"></a>

This document is a set of code conventions to be used in the Tem Remédio Aí project.


### Summary
1. [Naming Conventions](#head1)<br />
2. [Indentation](#head2)<br />
3. [File Organization](#head3)<br />
3.1 [Java's Originated files](#head4)<br />
3.1.1 [Starting Commentaries](#head5)<br />
3.1.2 [Packages and Imports](#head6)<br />
4. [Commentaries](#head7)<br />
4.1 [Commentaries Blocks](#head8)<br />
4.2 [Commentaries in Single Line](#head9)<br />
4.3 [Final Commentaries](#head10)<br />
4.4 [End of Line Commentaries](#head11)<br />
4.5 [Documentation Commentaries](#head12)<br />
5. [Declarations](#head13)<br />
5.1 [Numeber per line](#head14)<br />
5.2 [Initializations](#head15)<br />
5.3 [Colocation](#head16)<br />
5.4 [Class and Interface Declaration](#head17)<br />
6. [Instructions](#head18)<br />
6.1 [Simple Demonstrations](#head19)<br />
6.2 [Composite Instructions](#head20)<br />
6.3 [Return](#head21)<br />
6.4 [If, if-else, if else-if else](#head22)<br />
6.5 [For Instructions](#head23)<br />
6.6 [While Instructions](#head24)<br />
6.7 [Do-While Instructions](#head25)<br />
6.8 [Switch Instructions](#head26)<br />
6.9 [Try-catch Instructions](#head27)<br />
7. [Blank Spaces](#head28)<br />
7.1 [Blank Lines](#head29)<br />
7.2 [White Spaces](#head30)<br />

<a name="head1"></a>
### 1. NAMING CONVENTIONS:
###### [Summary](#summary1)
<p>Naming conventions make programs more comprehensible, making them easier to read. They may also give information about the identifying function, for example, when dealing with a constant, package ot class that may be useful for the code's comprehension.</p>

**1.1.** Classes and Interfaces <br /> <br />
Classes' names must be substantives, in PascalCase with first letter in Uppercase. Try to keep your class's name simple and descriptive. Avoid initials and abbreviations(unless the abbreviation is more used than the longest form).

```Java
// good example
public class SplashScreenActivity extends Activity {
```
```Java
// bad examples
public class splashScreenActivity extends Activity {
public class splash_screen_activity extends Activity {
public class SPLASH_SCREEN_AVTIVITY extends Activity {
```

**1.2.** Methods <br /> <br />
Methods' names must be verbs, in CamelCase with first letter in lowercase.

```Java
// good example
protected void onCreate(Bundle savedInstanceState) {
```
```Java
// bad examples
protected void OnCreate(Bundle savedInstanceState) {
protected void on_create(Bundle savedInstanceState) {
protected void ON_CREATE(Bundle savedInstanceState) {
```

**1.3.** Variables <br /> <br />
Except for variables, every instance, class and class constants are in CamelCase with first letter in lowercase. The variable's name should not begin with underscore '_' or dollar sign '$'. The name of the variablesmust be short, but significative. The common names for temporary variables are: 'i', 'j', 'k', 'm' and 'n' for integers; 'c' and 'd' for characters.

```Java
// good example
private EditText mEmailView;
```
```Java
// bad examples
private EditText _mEmailView;
private EditText $mEmailView;
private EditText mEmVi;
private EditText e;
```

**1.4.** Constants <br /> <br />
The name of the variables declared as class constants and ANSI constants should all be in uppercase, with words separated by underscores'_'.

```Java
// good example
private static final int WAIT_TIME = 2000;
```
```Java
// bad examples
private static final int waitTime = 2000;
private static final int wait_time = 2000;
private static final int WAITTIME = 2000;
```

**1.5.** Acronyms <br /> <br />
Acronyms treatment.

```Java
// good example
public static List<UBS> dataUbs;
```
```Java
// bad example
public static List<UBS> dataUBS;
```


<a name="head2"></a>
### 2. FORMATTING:
###### [Summary](#summary2)

**2.1.** Retreats must have 4 blank spaces, or a "tab" of 4 spaces;

```Java
// good example
for (int i = 0; i < filterList.size(); i++) {
    if(filterList.get(i).getUbsName().toUpperCase().contains(constraint)) {
        filteredUBSs.add(filterList.get(i));
```
```Java
// bad example
for (int i = 0; i < filterList.size(); i++) {
if(filterList.get(i).getUbsName().toUpperCase().contains(constraint)) {
filteredUBSs.add(filterList.get(i));
```

**2.2.** Before and after mathematical operators ( +, -, *, /, % ), logical operators ( &&, ||, ==, !=, <=, >=, >, < ) and attributions ( = ) there must have 1 blank space;

```Java
// good example
if (notificationList.size() >= 1) {
```
```Java
// bad example
if (notificationList.size()>=1) {
```

**2.3.** In attribution operators ++ and --, it's not necessary to use blank spaces between the attribute and the operator;

```Java
// good example
i++
```
```Java
// bad example
i ++
```

**2.4.** Before and after "{}" it's mandatory to add 1 blank space;

```Java
// good example
public String toString() { return getString(getTitleMedicineName()); }
```
```Java
// bad example
public String toString(){return getString(getTitleMedicineName());}
```

**2.5.** Before “(“ and “[“ or “]“ and “)” it's not necessary to add a blank space;

```Java
// good example
public String getUserInform()
```
```Java
// bad example
public String getUserInform ()
```

**2.6.** The lines must have a maximum of 80 characters.

```Java
// good example
builder.setMessage("User logged as " + currentUser.getUsername()
                 + ", wishes to leave this account?");
```
```Java
// bad example
builder.setMessage("User logged as " + currentUser.getUsername() + ", wishes to leave this account?");
```

**2.7.** To separate logical group, use a single blank line.

```Java
// good example
ViewPager mViewPager = (ViewPager) findViewById(R.id.container);
mViewPager.setAdapter(tabAdapter);

Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
setSupportActionBar(toolbar);
```
```Java
// bad example
ViewPager mViewPager = (ViewPager) findViewById(R.id.container);
mViewPager.setAdapter(tabAdapter);
Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
setSupportActionBar(toolbar);
```

**2.8.** The opening bracket must be in the same line of the function, in loops, conditional structure, classes and methods and the closing bracket must be in a line after the last line of code related to that structure.

```Java
// good example
if (validateInform()) {
```
```Java
// bad example
if (validateInform())
{
```

<a name="head3"></a>
### 3. COMMENTARIES:
###### [Summary](#summary3)
<p>Java Programs may have two types of commentaries: **implementation commentaries** and **documentation commentaries**. implementation commentaries are those delimited by /*...*/, and //. Documentation commentaries are delimited by /**...*/.</p>
<p>Documentation commentaries may be extracted to HTML using the Javadoc tool</p> The implementation documentation are destined to comment the code or for commentaries about a particular implementation. Documentation commentaries are destined to describe the code's specification from a implementation free perspective to be read by the developers.</p>
<p>The commentaries must contain only relevant information for the reading and comprehension of the program.</p>
<p>Note: The frequency of the commentaries sometimes reflects the bad quality of the code. When you feel compelled to add a commentary, consider rewriting the code to make it clearer.</p>

**3.1.** Header commentaries are used to provide file's desciptions. It's used at the beginning of each file.

```Java
// good example
/**
 * Medicine.java to define Remedio
 * Used to get data of medicine from Parse
 */
```
```Java
// bad example
No description.
```

**3.2.** Short commentaries may appear in a single line, with the same retreat as that  of the following code and must be initialized with uppercase.

```Java
// good example
// Do stuff with the user
AlertDialog.Builder builder = new AlertDialog.Builder(this);
```
```Java
// bad example
    // do stuff with the user
AlertDialog.Builder builder = new AlertDialog.Builder(this);
```

**3.3.** Commentaries that are too short may appear on the same line of the code they describe, but must be deslocated enough to separate it from the declarations and they are initialized with lowercase.

```Java
// good example
startActivity(loginActivity);          // inicia a loginActivity
```
```Java
// bad example
startActivity(loginActivity);// inicia a loginActivity
```

**3.4.** It's neccesary a blank line after opening a commentary with 2 or more lines inside a /* _ */.

```Java
// good example
/**
 * Medicine.java to define Remedio
 * Used to get data of medicine from Parse
 */
```
```Java
// bad example
/** Medicine.java to define Remedio
 * Used to get data of medicine from Parse
 */
```

**3.5.** Documentation commentaries describe Java classes, interfaces, constructors, methods and fields. Each doc commentary is defined within the commentary delimiters /**...*/, with a commentary per class, interface or member. This commentary has to appear immediately before the declaration.

```Java
// good example
/**
* getMedicineSESCode get the medicine code in "Secretaria de Estado de Saúde"
* @return string representing code of medicine
*/
```
```Java
// bad example
No commentaries.
```

**3.6.** Commentaries must be written in the language used to name variables, methods, etc.

```Java
// good example
// Reset errors.
mNameView.setError(null);
```
```Java
// bad example
// Reseta erros.
mNameView.setError(null);
```

**3.7.** Commentaries with a single line have to use // and with more than one line have to use /*...*/.

```Java
// good example
// Store values at the time of the login attempt.
```
```Java
// bad example
// getMedicineDescription to get the nome of the medicine from database
// @return string representing the name of the medicine
```

<a name="head4"></a>
### 4. DECLARATIONS:
###### [Summary](#summary4)

**4.1.** One declaration per line is recommended. Do not put different types in the same line.

```Java
// good example
CardListAdapterMedicine adapter;
List<Medicine> filterList;
```
```Java
// bad example
CardListAdapterMedicine adapter; List<Medicine> filterList, testList;
```

**4.2.** Initialize local variables where they are declared whenever possible.

```Java
// good example
private UserLoginTask mAuthTask = null;
```
```Java
// bad example
private UserLoginTask mAuthTask;
```

<a name="head5"></a>
### 5. INSTRUCTIONS:
###### [Summary](#summary5)

**5.1.** Each line must contain one dispatch at maximum.

```Java
// good example
AlertDialog dialog = builder.create();
dialog.show();
```
```Java
// bad example
AlertDialog dialog = builder.create(); dialog.show();
```

**5.2.** The return instruction with a value must not use parenthesis, unless they make the return value more evident somehow.

```Java
// good example
return true;
```
```Java
// bad example
return (true);
```

**5.3.** The if-else, do-while and try-catch instructions must follow the following formatations:

```Java
// good example
instruction (condition) {
    ...
} next instruction relative to the flow {
   ...
}
```
```Java
// bad example
instruction (condition) {
    ...
}
next instruction relative to the flow {
   ...
}
```

**5.4.** The switch instruction must have the following style:

```Java
// good example
switch (item.getItemId()) {
    case R.id.action_about:
        Intent aboutActivity = new Intent(this, AboutActivity.class);
        startActivity(aboutActivity);
        break;
    default:
        /* Nothing to do */
        break;
}
```
```Java
// bad example
switch (item.getItemId()) {
case R.id.action_about:
    Intent aboutActivity = new Intent(this, AboutActivity.class);
    startActivity(aboutActivity);
    break;
default:
    /* Nothing to do */
    break;
}
```

<a name="head6"></a>
### 6. GOOD MANNERS:
###### [Summary](#summary6)

**6.1.** Numbers or strings can not be used to indicate discreet values.

```Java
// good example
switch (item.getItemId()) {
    case R.id.action_about:
        Intent aboutActivity = new Intent(this, AboutActivity.class);
        startActivity(aboutActivity);
        break;
    default:
        /* Nothing to do */
        break;
}
```
```Java
// bad example
switch (item.getItemId()) {
    case 1:
        Intent aboutActivity = new Intent(this, AboutActivity.class);
        startActivity(aboutActivity);
        break;
    default:
        /* Nothing to do */
        break;
}
```

**6.2.** Use constants instead of fixed numbers and strings on the code.

```Java
// good example
private static final int LATITUDE_ZOOM = 13;
mMap.moveCamera(CameraUpdateFactory.newLatLngZoom(latLngValues, LATITUDE_ZOOM));
```
```Java
// bad example
mMap.moveCamera(CameraUpdateFactory.newLatLngZoom(latLngValues, 13));
```

<a name="head7"></a>
### 7. EXCEPTIONS:
###### [Summary](#summary7)

**7.1.** Exceptions should not be ignored.

**7.2.** Generic exception should not be catched.
