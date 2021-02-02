## How to add our custom command?

![](https://i.imgur.com/qGmrMpC.png)
* First of all, we need create the command file - for this mini-tutorial we name it ``name.ts``.
* You can name this command differently than in the mini-tutorial where we are describing about it.
* Next, we need import the ``Command`` type from ``types`` folder.

![](https://i.imgur.com/bssR6mJ.png)
* Finally we can do the exporting function for our command.

![](https://i.imgur.com/CnC3u9u.png)
* Then if you wrote all functions for the command, we can add it into ``Command Reader (index.ts)``

* In Command Reader you need to import command by adding.
```javascript
import {name} from './name.ts';
```

* After importing our newly created command we need to pass it to exported object.
```javascript
export default {
    say,
    name
}
```

Now you have added new command! :tada: :tada: