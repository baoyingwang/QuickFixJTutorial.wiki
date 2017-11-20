
* defensive - always set ValidateFieldsOutOfOrder and ValidateUnorderedGroupFields to N
Hard to promise the order because it will make enhancement very difficult. Set it to N will protect yourself

ValidateFieldsOutOfOrder
If set to N, fields that are out of order (i.e. body fields in the header, or header fields in the body) will not be rejected. Useful for connecting to systems which do not properly order fields.
Default :Y

ValidateUnorderedGroupFields
Session validation setting for enabling whether field ordering is * validated. Values are "Y" or "N". Default is "Y".

see: https://www.quickfixj.org/usermanual/1.6.4//usage/configuration.html


* defensive - always check isSetField whether before get value from a field
Otherwise, the method will throw FieldNotFound exception on empty value.
For some optional fields, it is possible that the field is NOT provided. You cannot use the common way - get value and check null/empty. I think this is a bad QFJ design.

I would suggest to write a wrapper to get value
e.g.

```
class QFJFieldGetter{

    public static String getString(FieldMap msgOrGroup, int tag){
        if(msgOrGroup.isSetField, tag){
            return msgOrGroup.getString(tag);
        }else{
            return null;
        }
    }
}
```

note: for the fields that you 100% confident with value, you can get directly. 
note: you should always catch exception while processing a message. If there is any problem on current message processing, you could skip it and process next.

