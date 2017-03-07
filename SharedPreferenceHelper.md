This class is used for performing operation on user defined android shared preference file.

## Usage

``` java
SharedPreferenceHelper.getString(yourContext, yourKey, defaultValue);
```
Above method is used to get the string value from default shared preference file.

``` java
SharedPreferenceHelper.getString(yourContext, yourFileName, yourKey, defaultValue);
```
Above method is used to get the string value from user-defined shared preference file.

``` java
SharedPreferenceHelper.setString(yourContext, yourKey, value);
```
Above method is used to set the string value to default shared preference file.

``` java
SharedPreferenceHelper.setString(yourContext, yourFileName, yourKey, value);
```
Above method is used to set the string value to user-defined shared preference file.

``` java
SharedPreferenceHelper.getInt(yourContext, yourKey, defaultValue);
```
Above method is used to get the integer value from default shared preference file.

``` java
SharedPreferenceHelper.getInt(yourContext, yourFileName, yourKey, defaultValue);
```
Above method is used to get the integer value from user-defined shared preference file.

``` java
SharedPreferenceHelper.setInt(yourContext, yourKey, value);
```
Above method is used to set the inetger value to default shared preference file.

``` java
SharedPreferenceHelper.setInt(yourContext, yourFileName, yourKey, value);
```
Above method is used to set the integer value to user-defined shared preference file.

``` java
SharedPreferenceHelper.getBoolean(yourContext, yourKey, defaultValue);
```
Above method is used to get the boolean value from default shared preference file.

``` java
SharedPreferenceHelper.getBoolean(yourContext, yourFileName, yourKey, defaultValue);
```
Above method is used to get the boolean value from user-defined shared preference file.

``` java
SharedPreferenceHelper.setBoolean(yourContext, yourKey, value);
```
Above method is used to set the boolean value to default shared preference file.

``` java
SharedPreferenceHelper.setBoolean(yourContext, yourFileName, yourKey, value);
```
Above method is used to set the boolean value to user-defined shared preference file.

``` java
SharedPreferenceHelper.remove(yourContext, yourKey);
```
Above method is used to remove the value from default shared preference file.

``` java
SharedPreferenceHelper.remove(yourContext, yourFileName, yourKey);
```
Above method is used to remove the value from user-defined shared preference file.

**BY DEFAULT IT IS USING "PREF" AS THE PREFERENCE FILE NAME**

If you want to change the file name use below code

``` java
SharedPreferenceHelper.PREF_FILE = "yourFileName";