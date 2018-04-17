
**[v0.34](/PdxCodeGuild/FlaskApp-Tutorial/compare/v0.33...v0.34?diff=split) -
Colors per user_role or item_status added to /list routes**

***

### Files changed (7)
* +1 -1 **[M]** [**web/app/item/templates/item_edit.html**](#file-webappitemtemplatesitem_edithtml-modified)
* +6 -1 **[M]** [**web/app/item/templates/item_list.html**](#file-webappitemtemplatesitem_listhtml-modified)
* +1 -1 **[M]** [**web/app/item/templates/item_view.html**](#file-webappitemtemplatesitem_viewhtml-modified)
* +1 -0 **[M]** [**web/app/user/templates/user_edit.html**](#file-webappusertemplatesuser_edithtml-modified)
* +6 -1 **[M]** [**web/app/user/templates/user_list.html**](#file-webappusertemplatesuser_listhtml-modified)
* +1 -0 **[M]** [**web/app/user/templates/user_profile.html**](#file-webappusertemplatesuser_profilehtml-modified)
* +1 -0 **[M]** [**web/app/user/templates/user_view.html**](#file-webappusertemplatesuser_viewhtml-modified)

### File web/app/item/templates/item_edit.html MODIFIED
* Add display class `panel-success`, `panel-warning` or `panel-danger` per `item.item_status`.
```html
 <div id="item_edit_panel" class="panel {%
-        if form.item_status.data == config['ITEM_STATUS_APPROVED'] %}panel-success{%
+        if form.item_status.data == config['ITEM_STATUS_COMPLETED'] %}panel-success{%
         elif form.item_status.data == config['ITEM_STATUS_DRAFT'] %}panel-warning{%
         elif form.item_status.data == config['ITEM_STATUS_HIDDEN'] %}panel-danger{%
         else %}panel-info{%
```

### File web/app/item/templates/item_list.html MODIFIED
* Add display class `success`, `warning` or `danger` per `item.item_status`.
```html
 {% for row in rows %}
-    <tr>
+    <tr class="{%
+        if row.item_status == config['ITEM_STATUS_COMPLETED'] %}success{%
+        elif row.item_status == config['ITEM_STATUS_DRAFT'] %}warning{%
+        elif row.item_status == config['ITEM_STATUS_HIDDEN'] %}danger{%
+        else %}{%
+        endif %}">
```

### File web/app/item/templates/item_view.html MODIFIED
* Add display class `panel-success`, `panel-warning` or `panel-danger` per `item.item_status`.
```html
 <div id="item_list_panel" class="panel {%
-        if item.item_status == config['ITEM_STATUS_APPROVED'] %}panel-success{%
+        if item.item_status == config['ITEM_STATUS_COMPLETED'] %}panel-success{%
         elif item.item_status == config['ITEM_STATUS_DRAFT'] %}panel-warning{%
         elif item.item_status == config['ITEM_STATUS_HIDDEN'] %}panel-danger{%
         else %}panel-info{%
         endif %}">
```

### File web/app/user/templates/user_edit.html MODIFIED
* Add display class `panel-success`, `panel-warning` or `panel-danger` per `user.user_role`.
```html
 <div id="user_edit_panel" class="panel {%
         if form.user_role.data == config['USER_ROLE_ADMIN'] %}panel-success{%
+        elif form.user_role.data == config['USER_ROLE_EDIT'] %}panel-warning{%
         elif form.user_role.data == config['USER_ROLE_NONE'] %}panel-danger{%
         else %}panel-info{%
         endif %}">
```

### File web/app/user/templates/user_list.html MODIFIED
* Add display class `success`, `warning` or `danger` per `user.user_role`.
```html
 {% for row in rows %}
-    <tr>
+    <tr class="{%
+        if row.user_role == config['USER_ROLE_ADMIN'] %}success{%
+        elif row.user_role == config['USER_ROLE_EDIT'] %}warning{%
+        elif row.user_role == config['USER_ROLE_NONE'] %}danger{%
+        else %}{%
+        endif %}">
```

### File web/app/user/templates/user_profile.html MODIFIED
* Add display class `panel-success` or `panel-warning` per `user.user_role`.
```html
 <div id="item_list_panel" class="panel {%
         if user.user_role == config['USER_ROLE_ADMIN'] %}panel-success{%
+        elif user.user_role == config['USER_ROLE_EDIT'] %}panel-warning{%
         else %}panel-info{%
         endif %}">
```

### File web/app/user/templates/user_view.html MODIFIED
* Add display class `panel-success`, `panel-warning` or `panel-danger` per `user.user_role`.
```html
 <div id="user_list_panel" class="panel {%
         if user.user_role == config['USER_ROLE_ADMIN'] %}panel-success{%
+        elif user.user_role == config['USER_ROLE_EDIT'] %}panel-warning{%
         elif user.user_role == config['USER_ROLE_NONE'] %}panel-danger{%
         else %}panel-info{%
         endif %}">
```

***
[Commit-v0.33](/PdxCodeGuild/FlaskApp-Tutorial/wiki/Commit-v0.33)
| Commit-v0.34 |
[Commit-v0.35](/PdxCodeGuild/FlaskApp-Tutorial/wiki/Commit-v0.35)
