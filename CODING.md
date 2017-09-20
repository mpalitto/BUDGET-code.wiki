## ADDING A NEW PAGE
from IONIC CLI:

```ionic generate page <page name>```

### LAZY LOADING
Usually MODULES are imported and declared in the ```src/app/app.modues.ts```

PAGES are IONIC modules, thus every time a page is added or removed the ```app.module.ts``` file as well as other pages will need to be edited.

LAZY LOADING allows to keep all the declaration files within the PAGE directory.

Follow the instructions on how to make a PAGE an NgModule: http://blog.ionic.io/ionic-and-lazy-loading-pt-1/

## PASSING DATA between PAGES
when navigating from one page to the other using PUSH offered by NavController, you can pass also data in form of a list of variables. The receiving page need to import both NavController and NavParams which give the methods to access the received data navParams.get().
http://www.gajotres.net/ionic-2-sharing-data-between-pagescomponents/
