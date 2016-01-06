# Coding Standard & Project Management

## Coding Standard
### Variable Name
Variable Names in both PHP and JavaScript should be in camel case
Request Parameters should be in underscore.
### File Names
File Names should in underscore. For CodeIgniter Class File, the first letter should be capitalized (This is based on CI3 Standard).
### Function
Functions are written in camel case. Complex and general purpose functions should be commented. Use the commenting format in netbeans(see sample below).
```
     /**
     * Load a Page Component to the Document.
     * @param {string} component The name of the component to be loaded
     * @param {function} callBack The function called after the component is loaded. This is where the purpose of loading a component being place
     * @returns {none}
     */
    function load_page_component(component, callBack){
        if($("."+component).length === 0 ){
            $.post("<?=base_url()?>system_application/loadPageComponent", {component : component}, function(data){
                $("#pageComponentContainer").append(data);
                callBack();
            });
        }else{
            callBack();
        }
        
    }
```
### JavaScript Object
JavaScript Class is written in camel case and the first letter is also capital. Its name should be related to its purpose
### Database
Table Names are singular. <br>
Column Names are underscore. Abbreviation such as ID should be all capitalize.

## Project Management
### Trello
**Team:**_WasteLine_

**Boards:**<br>
*_Database & API_*
*_Scrum_*