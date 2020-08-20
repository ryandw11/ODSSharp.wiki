Creating custom tags in ODSSharp is slightly different than in the Java version.
## Limitations
 - The id cannot be 0-15. (It is recommended you start at 20 and don't go into the negatives).  

## Creating the Tag
To create a tag just simply create a new class that implements [`Tag`](#) generic interface. In order to make a custom tag you must have a data type that you are "wrapping". In this example we will use a String and make a basic copy of the `StringTag`.
```c#
public class CustomTag : Tag<string> {
    public void SetValue(string s)
    {

    }

    public string GetValue()
    {
        return null;
    }

    public void SetName(string name)
    {
    }

    public string GetName()
    {
        return null;
    }

    public void WriteData(BigBinaryWriter dos)
    {

    }

    public Tag<string> CreateFromData(byte[] value)
    {
        return null;
    }

    public byte GetID()
    {
        return 0;
    }
}
```
At the top of the class add a name and value variable.
```c#
private string name;
private string value;
```
Then add a constructor that takes in the name and a byte array.   
**This constructor is required.** The constructor can only have two parameters, name and byte array, in that order. The name must be a string and the value must be a byte array.  
```c#
public CustomTag(string name, byte[] value) {
    this.name = name;
    CreateFromData(value);
}
```
**Tip:** You can have a second constructor that takes in the actual value as long as you have the constructor above also. Example:
```c#
public CustomTag(string name, string value) {
    this.name = name;
    this.value = value.
}
```
### Editing the Methods
Now it is time to go through and edit the methods. The name and value getters and setters should be simple to implement.
#### WriteData()
The write data method is called when ODS writes the tag to a file. In the write data method is a BigBinaryWriter parameter. (BigBinaryWriter is a custom version of the BinaryWriter that uses the Big Endian format).  
```c#
public void WriteData(BigBinaryWriter dos)
{
    dos.Write(GetID());
    MemoryStream memStream = new MemoryStream();
    BigBinaryWriter writer = new BigBinaryWriter(memStream);
    writer.Write((short)Encoding.UTF8.GetByteCount(name));
    writer.Write(Encoding.UTF8.GetBytes(name));
    writer.Write(Encoding.UTF8.GetBytes(value));

    dos.Write((int)writer.BaseStream.Length);
    writer.Close();
    dos.Write(memStream.ToArray());
}
```

`dos.Write(getID());` writes the id of the tag to the output.  
  
In order to get the length of the tag in bytes we create a temporary output stream that counts the number of bytes inside of it.  
```c#
MemoryStream memStream = new MemoryStream();
BigBinaryWriter writer = new BigBinaryWriter(memStream);
```
`writer.Write((short)Encoding.UTF8.GetByteCount(name));` This writes the length of the name. (It must be a short).  
`writer.Write(Encoding.UTF8.GetBytes(name));` Write the actual name of the tag.  
`writer.Write(Encoding.UTF8.GetBytes(value));` Write the actual value of the tag.  
  
`dos.Write((int)writer.BaseStream.Length);` Write the number of bytes in the temporary output stream into the main output stream.  
`writer.Close();` Closes the temporary writer.  
`dos.Write(memStream.ToArray());` Write the temporary output stream into the main output stream.  
  

**Tip:** If you want to write existing tags to the file you can by doing `tag.writeData(writer);` where `writer.Write(Encoding.UTF8.GetBytes(value));` is.

#### CreateFromData()
This method creates the tag from the provided byte array.  
```c#
public Tag<string> CreateFromData(byte[] value)
{
    this.value = Encoding.UTF8.GetString(value);
    return this;
}
```
Unlike the Java version, the value byte array only contains the information for that tag, not the entire file.  
  
**Tip:** If your tag is solely made up of pre-existing tags than you can use the [`ObjectDataStructure.getListData()`](#) static method to get a list of tags.  

#### GetId()
Finally, set the return value of GetID() to whatever you want it to be (within the limitations).
```java
 public byte getID() {
     return 20;
 }
```
### Final Example Code
```c#
class CustomTag : Tag<string>
{
    private string name;
    private string value;

    /**
     * This constructor is different from the Java version of ODS due to
     * limitations with Reflection.
     */
    public CustomTag(string name, byte[] value)
    {
        this.name = name;
        CreateFromData(value);
    }

    public CustomTag(string name, string value)
    {
        this.name = name;
        this.value = value;
    }

    public void SetValue(string s)
    {
        this.value = s;
    }

    public string GetValue()
    {
        return value;
    }

    public void SetName(string name)
    {
        this.name = name;
    }

    public string GetName()
    {
        return name;
    }

    public void WriteData(BigBinaryWriter dos)
    {
        dos.Write(GetID());
        MemoryStream memStream = new MemoryStream();
        BigBinaryWriter writer = new BigBinaryWriter(memStream);
        writer.Write((short)Encoding.UTF8.GetByteCount(name));
        writer.Write(Encoding.UTF8.GetBytes(name));
        writer.Write(Encoding.UTF8.GetBytes(value));

        dos.Write((int)writer.BaseStream.Length);
        writer.Close();
        dos.Write(memStream.ToArray());
    }

    public Tag<string> CreateFromData(byte[] value)
    {
        this.value = Encoding.UTF8.GetString(value);
        return this;
    }

    public byte GetID()
    {
        return 20;
    }
}
```

## Registering your Custom Tag
In order to use a custom tag in ODS you must register it. To do so just simply call the [`ODSUtil.regiseterCustomTag()`](#) static method and pass in an instance of your custom tag.  
```c#
ODSUtil.RegisterCustomTag(new CustomTag("", ""));
```
**Note:** The instance of the custom tag does not need a name or value.  
  
You can now use your custom tag like any other tag.  