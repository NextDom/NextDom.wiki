# **Quelques fonctions utiles pour développer un plugins**

## **Initialiser des champs d'E/S à la création d'un objet**

### **Initialiser une liste**

#### Code html

`                        <div class="col-sm-6">               
                            <div class="form-group">
                                <label class="col-sm-6 control-label">{{Mon paramètre}}</label>
                                <div class="col-sm-6">
                                    <select id="monParametre" type="text" class="eqLogicAttr form-control" data-l1key="configuration" data-l2key="monParametre">
                                        <option value="parametre1">{{Paramètre 1}}</option>
                                        <option value="parametre2">{{Paramètre 2}}</option>
                                    </select>
                                </div>
                            </div>
                        </div>
`
#### Code javascript (jQuery)

`
$(document).ready(function() {    
    if ($('#monParametre').val() == null) {
        $('#monParametre').val('parametre1');
    }});
`