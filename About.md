# PyBikes

PyBikes provides a set of tools to scrape bike sharing data from different 
websites and APIs, thus providing a coherent and generalized set of classes
and methods to access this sort of information. 

This library is distributed and intended mainly for statistics and data 
sharing projects. More importantly, it powers the [CityBikes] project.

## PyBikes 0.1

Let's call the first revision of PyBikes 0.1. In fact, 0.1 was just a mess of different python files scattered along a lib/ folder. I "learnt" Python developing it, hence all the gotchas present on the code:
* Over-inheritance and over-classing
* Lack of consistency
* Inexistent testing
* No packaging

## PyBikes 0.2
PyBikes 0.2 lives in the [experimental branch] for now. It is a complete rewrite in Python 3 of the last revision, and tries to solve all the inherent errors and deficiencies on 0.1:
* Instead of classes for all systems, you get instances
* Meta-data associated with each system
* Separated data files to declare systems.
* Almost-testing
* Documentation

See [architecture] for more details on implementation.

The library is composed of a set of base classes and a pack of 
data files that provide instances for all different systems.

Usual usage(:):

    >>> import pybikes
    
    # Capital BikeShare instantiation data is on bixi.json file under 'cabi'
    >>> capital_bikeshare = pybikes.getBikeShareSystem('bixi','cabi')

    # The instance contains all possible metadata regarding this system
    >>> print(capital_bikeshare.meta)
    {
        'name': 'Capital BikeShare', 
        'city': 'Washington, DC - Arlington, VA', 
        'longitude': -77.0363658, 
        'system': 'Bixi', 
        'company': 'PBSC', 
        'country': 'USA', 
        'latitude': 38.8951118
    }
    # The update method retrieves the list of stations
    >>> print(len(capital_bikeshare.stations))
    0
    >>> capital_bikeshare.update()
    >>> print(len(capital_bikeshare.stations))
    191
    >>> print(capital_bikeshare.stations[0])
    --- 31000 - 20th & Bell St ---
    bikes: 7
    free: 4
    latlng: 38.8561,-77.0512
    extra: {
        'installed': True, 
        'uid': 1, 
        'locked': False, 
        'removalDate': '', 
        'installDate': '1316059200000', 
        'terminalName': '31000', 
        'temporary': False, 
        'name': '20th & Bell St', 
        'latestUpdateTime': '1353454305589'
    }

    # Note that pybikes works as an instance factory and, alternately, you 
    # could get the same instance by passing the right arguments to a
    # desired class

    >>> from pybikes import BixiSystem
    >>> capital_bikeshare = BixiSystem(
            tag = 'foo_tag', 
            root_url = 'http://capitalbikeshare.com/data/stations/', 
            meta = {'foo':'bar'})

[architecture]: https://github.com/eskerda/PyBikes/wiki/architecture
[experimental branch]: https://github.com/eskerda/PyBikes/tree/experimental
[CityBikes]: http://www.citybik.es