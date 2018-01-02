_class_ pyongc.ongc.**Dso**(_name, returnDup=False_)

Defines a single Deep Sky Object from ONGC database.

A DSO object represents a single row from OpenNGC database, which corresponds to a Deep Sky Object from NGC or IC catalogs.

The class provides the following methods to access object data:
* \_\_init\_\_: Object constructor.
* \_\_str\_\_: Returns basic data of the object as a formatted string.
* getConstellation: Returns the constellation where the object is located.
* getCoords: Returns the coordinates of the object in J2000 Epoch.
* getCStarData: Returns data about central star of planetary nebulaes.
* getDec: Returns the Declination in J2000 Epoch.
* getDimensions: Returns object axes dimensions and position angle.
* getHubble: Returns the Hubble classification of the galaxy.
* getId: Returns the database Id of the object.
* getIdentifiers: Returns the alternative identifiers of the object.
* getMagnitudes: Returns the magnitudes of the object.
* getName: Returns the main identifier of the object.
* getNotes: Returns notes from NED and from ONGC author.
* getSurfaceBrightness: Returns the surface brightness value of the galaxy.
* getType: Returns the type of the object.
* getRA: Returns the Right Ascension in J2000 Epoch.
* xephemFormat: Returns object data in Xephem format.

### Methods description
**getCStarData()**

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

**getConstellation()**

Returns the constellation where the object is located.

**Returns:** 'constellation'

      >>> s = Dso("ngc1")
      >>> s.getConstellation()
      'Peg'

***

**getCoords()**

Returns the coordinates of the object in J2000 Epoch.

**Returns:** ((HH,MM,SS.SS),(+/-,DD,MM,SS.SS))

The value is espressed as a tuple of tuples with numerical values expressed as int or float:

    >>> s = Dso("ngc1")
    >>> s.getCoords()
    ((0, 7, 15.84), ('+', 27, 42, 29.1))

***

**getDec()**

Returns the Declination in J2000 Epoch.

**Returns:** '+/-DD:MM:SS.SS'

    >>> s = Dso("ngc1")
    >>> s.getDec()
    '+27:42:29.1'

***

**getDimensions()**

Returns a tuple with object axes dimensions (float) and position angle (int).

**Returns:** (MajAx, MinAx, P.A.)

Where values are not available a None type is returned.

    >>> s = Dso("ngc1")
    >>> s.getDimensions()
    (1.57, 1.07, 112)

***

**getHubble()**

Returns the Hubble classification of the object.

**Returns:** string

    >>> s = Dso("ngc1")
    >>> s.getHubble()
    'Sb'

***

**getId()**

Returns the database Id of the object.

**Returns:** int

    >>> s = Dso("ngc1")
    >>> s.getId()
    5612

***

**getIdentifiers()**

Returns a tuple of alternative identifiers of the object.

**Returns:** (‘Messier’, [NGC], [IC], [common names], [other])

If a field is empty a None type is returned:

    >>> s = Dso("ngc1")
    >>> s.getIdentifiers()
    (None, None, None, None, ['2MASX J00071582+2742291', 'IRAS 00047+2725', 'MCG +04-01-025', 'PGC 000564', 'UGC 00057'])

***

**getMagnitudes()**

Returns the magnitudes of the object as a tuple of floats.

**Returns:** (Bmag, Vmag, Jmag, Hmag, Kmag)

Where values are not available a None type is returned:

    >>> s = Dso("ngc1")
    >>> s.getMagnitudes()
    (13.4, None, 10.78, 10.02, 9.76)

***

**getName()**

Returns the main identifier of the object.

**Returns:** string

    >>> s = Dso("ngc1")
    >>> s.getName()
    'NGC0001'

***

**getNotes()**

Returns notes from NED and from ONGC author.

**Returns:** (‘nednotes’, ‘ongcnotes’)

    >>> s = Dso("ngc6543")
    >>> s.getNotes()
    ('Additional radio sources may contribute to the WMAP flux.', 'Dimensions taken from LEDA')

***

**getRA()**

Returns the Right Ascension in J2000 Epoch.

**Returns:** ‘HH:MM:SS.SS’

    >>> s = Dso("ngc1")
    >>> s.getRA()
    '00:07:15.84'

***

**getSurfaceBrightness()**

Returns the surface brightness value of the object.

**Returns:** float or None

    >>> s = Dso("ngc1")
    >>> s.getSurfaceBrightness()
    23.13

***

**getType()**

Returns the type of the object.

**Returns:** string

    >>> s = Dso("ngc1")
    >>> s.getType()
    'Galaxy'

***

**xephemFormat()**

Returns object data in Xephem format.

**Returns:** string

This function will produce a string containing information about the object suitable to be imported in other software that accept Xephem format (for example: [PyEphem](https://github.com/brandon-rhodes/pyephem)).

    >>> s = Dso("ngc1")
    >>> s.xephemFormat()
    'NGC0001,f|G,00:07:15.84,+27:42:29.1,13.4,,94.2|64.2|1.07'
