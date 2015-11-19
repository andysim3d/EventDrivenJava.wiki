Welcome to the EventDrivenJava wiki!

#Event Driven Wrapper
This repo is a simple event driven framework written by Core Java. Mainly use Java.lang.Reflection to implement Event trigger.

To use this, first import all classes.
Then write like below.



`

        /*new Event*/
        IEvent event = new Event("Event_name");

    /*Event arguments*/
    IEventArgs args= new EventArgs(Object [] your_parameter);
    event.setParam(args);

    /*Event Handler*/
    IHandler nshand = new NonStaticMethods( Object obj, Method trigger_method); //member method;
    IHandler shand = new StaticMethod(Method static_trigger_method); //static method

    /*register handler to event*/
    event.register(nshand);
    event.register(shand);

    /*trigger event*/
    event.trigger();

    /*remove handler*/
    event.remove(shand);
`

