The **pyongc.ongc** module provides the base class and methods to access OpenNGC database.

### Classes:
* [_Dso_](Dso-class-reference): the main class which describe a single row (object) from OpenNGC database.

### Methods:
* [_getNeighbors_](#ongcgetneighborsobj-separation-catalogall): Find all neighbors of a object within a user selected range.
* [_getSeparation_](#ongcgetseparationobj1-obj2-styleraw): Calculate the apparent angular separation between two objects.
* [_listObjects_](#ongclistobjectskwargs): Query DB for DSObjects with specific parameters.
* [_nearby_](#ongcnearbycoords_string-separation60-catalogall): Search for objects around given coordinates.
* [_printDetails_](#ongcprintdetailsdso): Prints a detailed description of the object in a formatted output.
* [_searchAltId_](#ongcsearchaltidname): Search a object in the database using an alternative identifier.

## Methods description
### ongc.**getNeighbors**(_obj_, _separation_, _catalog='all'_)

Find all neighbors of a object within a user selected range.

**Parameters:**
* **object** - a Dso object or a string which identifies the object
* **separation** (_float_) - maximum distance from the object expressed in arcmin
* **catalog** (_string - optional_) - filter for “NGC” or “IC” objects; default is 'all'

**Returns:** list of Dso objects within limits ordered by distance [(Dso,separation),]

This function is used to find all objects within a specified range from a given object. It requires an object as the starting point of the search (either a string containing the name or a Dso type) and a search radius expressed in arcmins. The maximum allowed search radius is 600 arcmin (10 degrees). It returns a list of of tuples with the Dso objects found in range and its distance, or an empty list  if no object is found:

    >>> s1 = Dso("ngc521")
    >>> getNeighbors(s1, 15) #doctest: +ELLIPSIS
    [(<__main__.Dso object at 0x...>, 0.13726168561986588), (<__main__.Dso object at 0x...>, 0.2414024394257306)]

    >>> getNeighbors("ngc521", 1)
    []

The optional _filter_ parameter can be used to filter the search to only NGC or IC objects:

    >>> getNeighbors("ngc521", 15, filter="NGC") #doctest: +ELLIPSIS
    [(<__main__.Dso object at 0x...>, 0.2414024394257306)]

***

### ongc.getSeparation(_obj1_, _obj2_, _style='raw'_)

Finds the apparent angular separation between two objects.

**Parameters:**
* **obj1** - first Dso object or string identifier
* **obj2** - second Dso object or string identifier
* **style** (_string - opt_) - use 'text' to return a string with degrees, minutes and seconds; default is 'raw'

**Returns:**
* if `style='raw'`: (angular separation (_float_), difference in A.R (_float_), difference in Dec (_float_))
* if `style='text'`: 'DD° MMm SS.SSs'

This function will compute the apparent angular separation between two objects, either identified with their names as strings or directly as Dso type. By default it returns a tuple containing the angular separation and the differences in A.R. and Declination expressed in degrees:

    >>> s1 = Dso("ngc1")
    >>> s2 = Dso("ngc2")
    >>> getSeparation(s1, s2)
    (0.030089273732482536, 0.005291666666666788, -0.02972222222221896)

    >>> getSeparation("ngc1", "ngc2")
    (0.030089273732482536, 0.005291666666666788, -0.02972222222221896)

With the optional parameter _style_ set to 'text', it returns a formatted string:

    >>> getSeparation("ngc1", "ngc2", style="text")
    '0° 1m 48.32s'

If one of the objects is not found in the database it returns a ValueError:

    >>> getSeparation("ngc1a", "ngc2")
    Traceback (most recent call last):
    ...
    ValueError: Object named NGC0001A not found in the database.

***

### ongc.listObjects(_\*\*kwargs_)

Query the database for DSObjects with specific parameters.

**Parameters:**
* **catalog** (_string - opt_) - filter for catalog. [NGC|IC|M]
* **type** (_string - opt_) - filter for object type. See OpenNGC types list.
* **constellation** (_string - opt_) - filter for constellation (three letters latin form - e.g. “And”)
* **minSize** (_float - opt_) - filter for objects with MajAx >= minSize(arcmin)
* **maxSize** (_float - opt_) - filter for objects with  MajAx < maxSize(arcmin) OR MajAx not available
* **upToBMag** (_float - opt_) - filter for objects with B-Mag brighter than value
* **upToVMag** (_float - opt_) - filter for objects with V-Mag brighter than value
* **withname** (_bool - opt_) - filter for objects with common names

**Returns:** [Dso,]

This function returns a list of all DSObjects that match user defined parameters. If no argument is passed to the function, it returns all the objects from the database:

    >>> objectList = listObjects()
    >>> len(objectList)
    13954

Filters are combined with “AND” in the query; only one value for filter is allowed:

    >>> objectList = listObjects(catalog="NGC", constellation="Boo")
    >>> len(objectList)
    281

Duplicated objects are not resolved to main objects:

    >>> objectList = listObjects(type="Dup")
    >>> print(objectList[0])
    IC0011, Duplicated record in Cas

The _maxSize_ filter will include objects with no size recorded in database:

    >>> objectList = listObjects(maxSize=0)
    >>> len(objectList)
    2015

***

### ongc.nearby(_coords_string_, _separation=60_, _catalog='all'_)

Search for objects around given coordinates.

**Parameters:**
* **string_coords** (_string _) - A.R. and Dec of the center of search
* **separation** (_int_) - search radius expressed in arcmin; default 60
* **catalog** (_string - optional_) - filter for “NGC” or “IC” objects; default is 'all'

**Returns:** list of Dso objects within limits ordered by distance [(Dso,separation),]

Returns all objects around a point expressed by the coords parameter and within a search radius expressed by the separation parameter. Coordinates must be Right Ascension and Declination expressed as a string in the form "HH:MM:SS.ss +/-DD:MM:SS.s".

The maximum allowed search radius is 600 arcmin (10 degrees) and default value is 60.

It returns a list of of tuples with the Dso objects found in range and its distance, or an empty list if no object is found:

    >>> nearby('11:08:44 -00:09:01.3') #doctest: +ELLIPSIS
    [(<__main__.Dso object at 0x...>, 0.1799936868460791), (<__main__.Dso object at 0x...>, 0.7398295985600021), (<__main__.Dso object at 0x...>, 0.9810037613087355)]

The optional "catalog" parameter can be used to filter the search to only NGC or IC objects:

    >>> nearby('11:08:44 -00:09:01.3', separation=60, catalog='NGC') #doctest: +ELLIPSIS
    [(<__main__.Dso object at 0x...>, 0.7398295985600021)]


### ongc.printDetails(_dso_)

Prints a detailed description of the object in a formatted output.

**Parameters:**
* **dso** - a Dso object or a string with the NGC/IC identifier

**Returns:** _string_

This function prints all the available details of the object, formatted in a way to fit  a 80cols display. The object can be identified by its name as a string or by a Dso type:

    >>> printDetails("ngc1")
    +-----------------------------------------------------------------------------+
    | Id: 5612      Name: NGC0001           Type: Galaxy                          |
    | R.A.: 00:07:15.84      Dec.: +27:42:29.1      Constellation: Peg            |
    +-----------------------------------------------------------------------------+
    | Major axis: 1.57'      Minor axis: 1.07'      Position angle: 112°          |
    | B-mag: 13.4    V-mag: N/A     J-mag: 10.78   H-mag: 10.02   K-mag: 9.76     |
    |                                                                             |
    | Surface brightness: 23.13     Hubble classification: Sb                     |
    +-----------------------------------------------------------------------------+
    | Other identifiers:                                                          |
    |    2MASX J00071582+2742291, IRAS 00047+2725, MCG +04-01-025, PGC 000564,    |
    |    UGC 00057                                                                |
    +-----------------------------------------------------------------------------+

If the object is not found in the database it returns a ValueError:

    >>> printDetails("ngc1a")
    Traceback (most recent call last):
    ...
    ValueError: Object named NGC0001A not found in the database.

***

### ongc.searchAltId(_name_)

Search in the database using an alternative identifier.

**Parameters:**
* **name** (_string_) - alternative identifier to search for

**Returns:** Dso object

This function searches the name passed as parameter in the “alternative identifiers” field of the database. Currently it supports searching for identifiers from these catalogs: LBN, Messier, MWSC, PGC, UGC. The function return the founded Dso object.

    >>> searchAltId("pgc5") #doctest: +ELLIPSIS
    <__main__.Dso object at 0x...>

    >>> searchAltId("pc5")
    Traceback (most recent call last):
    ...
    ValueError: Wrong object name. Search can be performed for Messier, PGC, LBN, MWSC or UGC catalogs.

If no object has been found, it returns a string:

    >>> searchAltId("pgc555")
    'Object not found.'
 
