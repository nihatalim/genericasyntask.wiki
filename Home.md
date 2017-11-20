# Welcome to the genericasyntask wiki!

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

