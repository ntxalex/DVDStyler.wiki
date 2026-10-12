# How to create new buttons

To create a new button you need to draw it using e.g. [Inkscape](http://inkscape.org/) and save as SVG file.
Then please follow the instructions below.

1. Change the extension from `.svg` to `.xml` and save in the subfolder `buttons` in the DVDStyler program folder.

2. Add the following lines at the beginning of the file (after `<?xml ...?>`, but before `<svg ...>`):

   ```xml
   <button>
     <title>My Button</title>
   ```

3. Add the following line at the end of the file:

   ```xml
   </button>
   ```

4. Find the first `svg` tag, e.g.:

   ```xml
   <svg
      ...
      width="100"
      height="150"
      ...
   ```

   and add the `viewBox` attribute to it, if it doesn't exist yet:

   ```xml
   <svg
      ...
      width="100"
      height="150"
      viewBox="0 0 100 150"
      ...
   ```

Now you can test your button in DVDStyler. But it doesn't have any parameter (in the property dialog).

To define a parameter you need to add the following lines to your file before the last line (`</button>`):

```xml
<parameters>
  <parameter>
    <title>Button color</title>
    <name>color</name>
    <type>colour</type>
    <element>id_of_the_element</element>
    <attribute>fill</attribute>
    <changeable/>
    <default-value>
      <highlighted>#ffffff</highlighted>
      <selected>#ffffff</selected>
    </default-value>
  </parameter>
</parameters>
```

Replace "id_of_the_element" with the id of the SVG element, the color of which you want to be changeable.
You can also use more than one id separated by comma.

## An Example

So if you have the following SVG file:

```xml
<?xml version="1.0"?>
<!-- Created with Inkscape  -->
<svg width="100" height="50" xmlns:svg="http://www.w3.org/2000/svg" xmlns="http://www.w3.org/2000/svg">
    <path id="arrow"
      style="stroke:#ffffff;stroke-width:3;stroke-linejoin:round;fill:#8080F0;"
      d="M65,18 h-60 v14 h60 l-10,15 l40,-22 l-40,-22 z" />
</svg>
```

Then the DVDStyler button file can look like:

```xml
<?xml version="1.0"?>
<button>
  <title>Arrow</title>
  <svg width="100" height="50" viewBox="0 0 100 50" xmlns:svg="http://www.w3.org/2000/svg" xmlns="http://www.w3.org/2000/svg">
    <path
      id="arrow"
      style="stroke:#ffffff;stroke-width:3;stroke-linejoin:round;fill:#8080F0;"
      d="M65,18 h-60 v14 h60 l-10,15 l40,-22 l-40,-22 z" />
  </svg>
  <parameters>
    <parameter>
      <title>Colour of the arrow</title>
      <name>arrow</name>
      <type>colour</type>
      <element>arrow</element>
      <attribute>fill</attribute>
      <changeable/>
      <default-value>
         <highlighted>#0000FF</highlighted>
         <selected>#FF0000</selected>
      </default-value>
    </parameter>
  </parameters>
</button>
```

## Third-Party Guides

- [Tutorial](http://mikesgeneralblog.blogspot.de/2006/08/creating-new-buttons-for-dvdstyler_04.html) from Mike's Blog
- Phantom Gadgeteer's [guide](http://home.earthlink.net/~litefrozen/downloads/DVDStyler_Custom_Frame_Button_Tutorial_ver%201.0.pdf) and [example button](http://home.earthlink.net/~litefrozen/downloads/tutorialexample.zip)

[Back to Home](Home.md)
