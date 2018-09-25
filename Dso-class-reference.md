_class_ pyongc.ongc.**Dso**(_name_, _returnDup=False_)

Defines a single Deep Sky Object from ONGC database.

**Parameters:**
* **name** (_string_)- identifier of the NGC or IC object
* **returnDup** (_bool - opt_) - if True, Dup objects are not resolved to the correspondent main object

A DSO object represents a single row from OpenNGC database, which corresponds to a Deep Sky Object from NGC or IC catalogs.

The class provides the following methods to access object data:
* [_getConstellation_](#getconstellation): Returns the constellation where the object is located.
* [_getCoords_](#getcoords): Returns the coordinates of the object in J2000 Epoch as numpy array.
* [_getCStarData_](#getcstardata): Returns data about central star of planetary nebulaes.
* [_getDec_](#getdec): Returns the Declination in J2000 Epoch in string format.
* [_getDimensions_](#getdimensions): Returns object axes dimensions and position angle.
* [_getHubble_](#gethubble): Returns the Hubble classification of the galaxy.
* [_getId_](#getid): Returns the database Id of the object.
* [_getIdentifiers_](#getidentifiers): Returns the alternative identifiers of the object.
* [_getMagnitudes_](#getmagnitudes): Returns the magnitudes of the object.
* [_getName_](#getname): Returns the main identifier of the object.
* [_getNotes_](#getnotes): Returns notes from NED and from ONGC author.
* [_getSurfaceBrightness_](#getsurfacebrightness): Returns the surface brightness value of the galaxy.
* [_getType_](#gettype): Returns the type of the object.
* [_getRA_](#getra): Returns the Right Ascension in J2000 Epoch in string format.
* [_xephemFormat_](#xephemformat): Returns object data in Xephem format.

## Methods description
### getCStarData()

Returns data about central star of planetary nebulaes.

**Returns:** ([cstar identifiers], cstar UMag, cstar BMag, cstar VMag)

If the DSO object is a Planetary Nebulae, this method will return a tuple with the central star identifiers and its magnitudes in U-B-V bands:

    >>> s = Dso("ngc1535")
    >>> s.getCStarData()
    (['BD -13 842', 'HD 26847'], None, 12.19, 12.18)

If the object is not a PN it returns all None values:

    >>> s = Dso("ngc1")
    >>> s.getCStarData()
    (None, None, None, None)

***

### getConstellation()

Returns the constellation where the object is located.

**Returns:** 'constellation'

      >>> s = Dso("ngc1")
      >>> s.getConstellation()
      'Peg'

***

### getCoords()

Returns the coordinates of the object in J2000 Epoch as numpy array.

**Returns:** array(\[[HH., MM., SS.ss\],\[DD., MM., SS.ss\]])

The value is espressed as a tuple of tuples with numerical values expressed as int or float:

    >>> s = Dso("ngc1")
    >>> s.getCoords()
    array(\[[ 0.  ,  7.  , 15.84],
           [27.  , 42.  , 29.1 \]])

***

### getDec()

Returns the Declination in J2000 Epoch in string format.

**Returns:** '+/-DD:MM:SS.SS'

    >>> s = Dso("ngc1")
    >>> s.getDec()
    '+27:42:29.1'
    
    >>> s = Dso("ngc6991")
    >>> s.getDec()
    'N/A'

***

### getDimensions()

Returns a tuple with object axes dimensions (float) and position angle (int).

**Returns:** (MajAx, MinAx, P.A.)

Where values are not available a None type is returned.

    >>> s = Dso("ngc1")
    >>> s.getDimensions()
    (1.57, 1.07, 112)

***

### getHubble()

Returns the Hubble classification of the object.

**Returns:** string

    >>> s = Dso("ngc1")
    >>> s.getHubble()
    'Sb'

***

### getId()

Returns the database Id of the object.

**Returns:** int

    >>> s = Dso("ngc1")
    >>> s.getId()
    5612

***

### getIdentifiers()

Returns a tuple of alternative identifiers of the object.

**Returns:** (‘Messier’, [NGC], [IC], [common names], [other])

If a field is empty a None type is returned:

    >>> s = Dso("ngc1")
    >>> s.getIdentifiers()
    (None, None, None, None, ['2MASX J00071582+2742291', 'IRAS 00047+2725', 'MCG +04-01-025', 'PGC 000564', 'UGC 00057'])

***

### getMagnitudes()

Returns the magnitudes of the object as a tuple of floats.

**Returns:** (Bmag, Vmag, Jmag, Hmag, Kmag)

Where values are not available a None type is returned:

    >>> s = Dso("ngc1")
    >>> s.getMagnitudes()
    (13.4, None, 10.78, 10.02, 9.76)

***

### getName()

Returns the main identifier of the object.

**Returns:** string

    >>> s = Dso("ngc1")
    >>> s.getName()
    'NGC0001'

***

### getNotes()

Returns notes from NED and from ONGC author.

**Returns:** (‘nednotes’, ‘ongcnotes’)

    >>> s = Dso("ngc6543")
    >>> s.getNotes()
    ('Additional radio sources may contribute to the WMAP flux.', 'Dimensions taken from LEDA')

***

### getRA()

Returns the Right Ascension in J2000 Epoch in string format.

**Returns:** ‘HH:MM:SS.SS’

    >>> s = Dso("ngc1")
    >>> s.getRA()
    '00:07:15.84'
    
    >>> s = Dso("ngc6991")
    >>> s.getRA()
    'N/A'

***

### getSurfaceBrightness()

Returns the surface brightness value of the object.

**Returns:** float or None

    >>> s = Dso("ngc1")
    >>> s.getSurfaceBrightness()
    23.13

***

### getType()

Returns the type of the object.

**Returns:** string

    >>> s = Dso("ngc1")
    >>> s.getType()
    'Galaxy'

***

### xephemFormat()

Returns object data in Xephem format.

**Returns:** string

This function will produce a string containing information about the object suitable to be imported in other software that accept Xephem format (for example: [PyEphem](https://github.com/brandon-rhodes/pyephem)).

    >>> s = Dso("ngc1")
    >>> s.xephemFormat()
    'NGC0001,f|G,00:07:15.84,+27:42:29.1,13.4,,94.2|64.2|1.07'
