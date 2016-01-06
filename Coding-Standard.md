# Coding Standard
## Variable Name
Variable Names in both PHP and JavaScript should be in camel case
Request Parameters should be in underscore.
## File Names
File Names should in underscore. For CodeIgniter Class File, the first letter should be capitalized (This is based on CI3 Standard).
## Function
       /**
         * Load a Page Component to the Document.
         * @param {string} component The name of the component to be loaded
         * @param {function} callBack The function called after the component is loaded. This is where the purpose of loading a component being place
         * @returns {none}
         */
         function loadPageComponent(component, callBack){
            if($("."+component).length === 0 ){
                $.post("<?=base_url()?>system_application/loadPageComponent", {component : component}, function(data){
                    $("#pageComponentContainer").append(data);
                    callBack();
                });
            }else{
                callBack();
            }
            
         }
## JavaScript Object
## Database
Table Names are singular. 
Column Names are underscore. Abbreviation such as ID should be all capitalize.
