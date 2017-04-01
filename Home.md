# **VMAP**
Library to facilitate and expedite the implementation of maps in your project
## **Requirements**
The libray requires Android **API level 15+.**

## **Demo**
<img src="https://github.com/rviannaoliveira/VMap/blob/master/images/first.png" width="360" height="600">
<img src="https://github.com/rviannaoliveira/VMap/blob/master/images/second.png" width="360" height="600">

## **Installation**
Step 1. Add it in your root build.gradle at the end of repositories:

```gradle
allprojects {
    repositories {
       url 'https://jitpack.io' }
    }
}
```
Step 2. Add the dependency
```gradle
dependencies {
    compile 'com.github.rviannaoliveira:VMap:v1.0'
}
```

## **Usage**
Declare a variable in Activity or Fragment to get later
```java
private final int RESULT_MAP = 1234;
```
and add it as you call a Activity or Fragment
```java
Intent intent = new Intent(context, MapsActivity.class);
this.startActivityForResult(map, RESULT_MAP); //Activity 
getActivity().startActivityForResult(map, RESULT_MAP); //Fragment
```

then you will receive the LatLng 
```java
    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (RESULT_MAP == requestCode && resultCode == Activity.RESULT_OK) {
            LatLng latLng = MapsUtil.getLatLgn(data.getExtras());
        }
    }
```

















