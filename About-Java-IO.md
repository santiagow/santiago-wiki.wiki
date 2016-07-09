1. How to generate default `serialVersionUID` by code?
```
ObjectStreamClass sc = ObjectStreamClass.lookup(${class_name}.class);
long serialId = sc.getSerialVersionUID();
System.out.println(serialId);
```