### [Home](https://github.com/ocariot/account/wiki)

### Integration endpoints

### auth

* [POST auth](https://github.com/ocariot/account/wiki/POST-Auth)

### users

* [DELETE users](https://github.com/ocariot/account/wiki/DELETE-users)
* [PUT users.password](https://github.com/ocariot/account/wiki/PUT-users.password)
* [POST users.reset-password](https://github.com/ocariot/account/wiki/POST-users.reset_password)

### institutions

* [POST institutions](https://github.com/ocariot/account/wiki/POST-institutions)
* [GET institutions](https://github.com/ocariot/account/wiki/GET-institutions)
* [GET institutions.inst_id](https://github.com/ocariot/account/wiki/GET-institution-by-ID)
* [PATCH institutions.inst_id](https://github.com/ocariot/account/wiki/PATCH-institution-by-ID)
* [DELETE institutions.inst_id](https://github.com/ocariot/account/wiki/DELETE-institution-by-ID)

### children

* [POST children](https://github.com/ocariot/account/wiki/POST-children)
* [GET children](https://github.com/ocariot/account/wiki/GET-children)
* [GET children.child_id](https://github.com/ocariot/account/wiki/GET-child-by-ID)
* [PATCH children.child_id](https://github.com/ocariot/account/wiki/PATCH-child-by-ID)

### families

* [POST families](https://github.com/ocariot/account/wiki/POST-families)
* [GET families](https://github.com/ocariot/account/wiki/GET-families)
* [GET families.family_id](https://github.com/ocariot/account/wiki/GET-family-by-ID)
* [PATCH families.family_id](https://github.com/ocariot/account/wiki/PATCH-family-by-ID)

### families.children

* [GET families.children](https://github.com/ocariot/account/wiki/GET-families.children)
* [POST families.children](https://github.com/ocariot/account/wiki/POST-families.children)
* [DELETE families.children](https://github.com/ocariot/account/wiki/DELETE-families.children)

### educators

* [POST educators](https://github.com/ocariot/account/wiki/POST-educators)
* [GET educators](https://github.com/ocariot/account/wiki/GET-educators)
* [GET educators.edu_id](https://github.com/ocariot/account/wiki/GET-educator-by-ID)
* [PATCH educators.edu_id](https://github.com/ocariot/account/wiki/PATCH-educator-by-ID)

### educators.children.groups

* [POST educators.children.groups](https://github.com/ocariot/account/wiki/POST-educator-children-group)
* [GET educators.children.groups](https://github.com/ocariot/account/wiki/GET-educator-children-groups)
* [GET educators.children.groups.group_id](https://github.com/ocariot/account/wiki/GET-educator-children-group-by-ID)
* [PATCH educators.children.groups.group_id](https://github.com/ocariot/account/wiki/PATCH-educator-children-group-by-ID)
* [DELETE educators.children.groups.group_id](https://github.com/ocariot/account/wiki/DELETE-educator-children-group-by-ID)

### healthprofessionals

* [POST healthprofessionals](https://github.com/ocariot/account/wiki/POST-healthprofessionals)
* [GET healthprofessionals](https://github.com/ocariot/account/wiki/GET-healthprofessionals)
* [GET healthprofessionals.hprof_id](https://github.com/ocariot/account/wiki/GET-health-professional-by-ID)
* [PATCH healthprofessionals.hprof_id](https://github.com/ocariot/account/wiki/PATCH-health-professional-by-ID)

### healthprofessionals.children.groups

* [POST healthprofessionals.children.groups](https://github.com/ocariot/account/wiki/POST-health-professional-children-group)
* [GET healthprofessionals.children.groups](https://github.com/ocariot/account/wiki/GET-health-professional-children-groups)
* [GET healthprofessionals.children.groups.group_id](https://github.com/ocariot/account/wiki/GET-health-professional-children-group-by-ID)
* [PATCH healthprofessionals.children.groups.group_id](https://github.com/ocariot/account/wiki/PATCH-health-professional-children-group-by-ID)
* [DELETE healthprofessionals.children.groups.group_id](https://github.com/ocariot/account/wiki/DELETE-health-professional-children-group-by-ID)

### applications

* [POST applications](https://github.com/ocariot/account/wiki/POST-applications)
* [GET applications](https://github.com/ocariot/account/wiki/GET-applications)
* [GET applications.app_id](https://github.com/ocariot/account/wiki/GET-application-by-ID)
* [PATCH applications.app_id](https://github.com/ocariot/account/wiki/PATCH-application-by-ID)

### Error patterns

#### 400 Validation Errors

* [Invalid ID](https://github.com/ocariot/account/wiki/Validation-errors#invalid-id)
* [Invalid JSON format](https://github.com/ocariot/account/wiki/Validation-errors#invalid-json-format)
* [Missing fields](https://github.com/ocariot/account/wiki/Validation-errors#missing-fields)
* [Empty string](https://github.com/ocariot/account/wiki/Validation-errors#empty-string)
* [Invalid string](https://github.com/ocariot/account/wiki/Validation-errors#invalid-string)
* [Unregistered institution](https://github.com/ocariot/account/wiki/Validation-errors#unregistered-institution)
* [Unregistered children](https://github.com/ocariot/account/wiki/Validation-errors#unregistered-children)
* [Invalid children attribute type](https://github.com/ocariot/account/wiki/Validation-errors#invalid-children-attribute-type)
* [Invalid children items](https://github.com/ocariot/account/wiki/Validation-errors#invalid-children-items)
* [Empty ID(s) in children attribute](https://github.com/ocariot/account/wiki/Validation-errors#empty-ids-in-children-attribute)
* [ID(s) with invalid format in children](https://github.com/ocariot/account/wiki/Validation-errors#ids-with-invalid-format-in-children)
* [Attempting to update password on wrong route](https://github.com/ocariot/account/wiki/Validation-errors#attempting-to-update-password-on-wrong-route)

#### [401 Authentication Error](https://github.com/ocariot/account/wiki/Authentication-error)

#### [403 Permission Error](https://github.com/ocariot/account/wiki/Permission-Error)

#### [404 Not Found Error](https://github.com/ocariot/account/wiki/Not-Found-Error)

#### [409 Conflict Error](https://github.com/ocariot/account/wiki/Conflict-Error)

#### [429 Too Many Requests Error](https://github.com/ocariot/account/wiki/Too-Many-Requests-Error)

#### [500 Internal Server Error](https://github.com/ocariot/account/wiki/Internal-Server-Error)
