# Welcome to the genericasyntask wiki!

# **HOW TO INSTALL**   [![](https://jitpack.io/v/nihatalim/genericasyntask.svg)](https://jitpack.io/#nihatalim/genericasyntask)
To get a Git project into your build:

**Step 1.** Add the JitPack repository to your build file

`allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}`

**Step 2.** Add the dependency

`dependencies {
	        compile 'com.github.nihatalim:genericasyntask:v1.0'
	}`

***


This project purpose is creation of parameteric AsynTask class. For doing this, GenericTaskBuilder can help you. 

## Requirements

* GenericTask(extends AsynTask)
* GenericTaskBuilder
* OnBackgroundState(interface)
* OnPostState(interface)
* OnPreState(interface)


## GenericTaskBuilder

GenericTaskBuilder wrote for manage GenericTask. So it has some methods to creation of GenericTask. 

### public static GenericTaskBuilder instance()
You can get an instance of GenericTaskBuilder. You don't need to doing {new} this class for take an instance.

### public GenericTaskBuilder build()
You can create an instance of GenericTask inside GenericTaskBuilder. 

## Usage

### Example
[MainActivity.java](https://github.com/nihatalim/genericasyntask/blob/master/app/src/main/java/com/nihatalim/genericasyntask/MainActivity.java) 42. row

