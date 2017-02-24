## SharedPreferenceHelper

This class is used for performing operation on android shared preferences.

### Usage

This class is used for performing operation on android shared preferences.

``` java
SharedPreferenceHelper.getString(yourContext, yourKey, defaultValue);
```
``` java
SharedPreferenceHelper.setString(yourContext, yourKey, value);
```
``` java
SharedPreferenceHelper.getInt(yourContext, yourKey, defaultValue);
```
``` java
SharedPreferenceHelper.setInt(yourContext, yourKey, value);
```
``` java
SharedPreferenceHelper.getBoolean(yourContext, yourKey, defaultValue);
```
``` java
SharedPreferenceHelper.setBoolean(yourContext, yourKey, value);
```
``` java
SharedPreferenceHelper.remove(yourContext, yourKey);
```

**BY DEFAULT IT IS USING "PREF" AS THE PREFERENCE FILE NAME**

If you want to change the file name use below code

``` java
SharedPreferenceHelper.PREF_FILE = "yourFileName";