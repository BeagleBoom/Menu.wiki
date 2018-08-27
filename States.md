# Overview
The menu uses a stack based approach to transition between different *states*. Each state represents the logic for one screen, which can be displayed in the browser. In addition to states, it is possible to add views, which consists of html and JS code which is run in the browser.

# States
Each state has to be put in its own file, located in the `states` directory. The file has to export a function with the parameters `helperFunctions`and `api` and return an object with the following keys.

<dl>
  <dt>name</dt>
  <dd>The name of the state. It is used to load the state via the API.</dd>
  <dt>captions</dt>
  <dd>The captions which should be displayed below the buttons and above the rotary encoders. The keys can be A, B,C and D for the buttons and R1, R2, R3 and R4 for the encoders. The values can either be the text which should be displayed or a colon in conjunction with a Fontawesome icon name([https://fontawesome.com/icons?d=gallery&m=free]). If a key is left out, the corresponding caption is hidden on that screen.</dd>
  <dt>data</dt>
  <dd>The mutable parts of the states data. </dd>
  <dt>start</dt>
  <dd>The function is called when the state is loaded and put on the stack.</dd>
  <dt>resume</dt>
  <dd>This function is called when a state is being resumed. This happens when a loaded state loads another state, which later is unloaded.</dd>
  <dt>events</dt>
  <dd>An object which holds the callback functions for incoming events. The key represents the event name. The value has to be an array with check-callback pairs (described below)</dd>
  <dt>extends</dt>
  <dd>An array with state which events should be inherited. The events are added </dd>
</dl>

## Example state
```js
module.exports = ({Arg0, Else}, api) => {
    return {
        name: "root",
        captions: {
            "A": ":battery-half",//Icon
            "C": "Search",//text
            "D": "Record"
        },

        data: {
            settings: {}
        },
        resume: (name, returnData, data) => {
            console.log("Resume root from:", name, returnData);
            console.log("a", data);
            api.getSettings().then((tmp) => {
                data.settings = tmp
            });
            api.display("root", data);
        },
        start: (data) => {
            api.display("root", data);
        },

        events: {
            "BUTTON_UP": [
                [Arg0("A"), [
                    (api, data, event) => {
                        api.pushState("load_sample", data);
                    }
                ]],
                [Arg0("C"), [
                    (api, data, event) => {
                        api.pushState("sample_search", data);
                    }
                ]],
                [Arg0("D"), [
                    (api, data, event) => {
                        api.pushState("sample_record", data);
                    }
                ]]
            ]
        }
    };
};
``` 
## Event Handler
The entries of the events array have to be an array where the first element has to be a function which later is called with the events parameters. The function should check if the handler has to be called for the specific event and return the results in form of a boolean value. All other entries are the actual callback function which are called with the `api`, the states `data` and the event.

```js
[
  (parameters)=>parameters[0]>5,
  (api,data,{event,data})=>{console.log("The first parameter is > 5!")},
  (api,data,{event,data})=>{console.log("I am also being called :-)")}
]
```