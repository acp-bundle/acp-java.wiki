The ACP is capable to load Admin rights from Forum contact details into your server configuration files. These Admin right are assigned based on Forum user groups. The configuration looks like this:

```json
[
{
    "location" : "<location id>",
    "field_id" : "<field id>",
    "groups" : [
        {
            "role" : "<role 1>",
            "groups" : "<groups 1>"
        },
        {
            "role" : "<role 2>",
            "groups" : "<groups 2>"
        }]
}
]
```

Replace `<..>` with the according values (without < or >):

* `<location id>` is the id of your forum location
* `<field id>` should be the id of the user contact detail. This depends on the type of Forum that you use. Ask the support team for help!
* `<groups 1/2>` are the comma separated usergroups. <role 1/2> is the role that the in-game admin will receive. In case of prbf2 this will be 0, 1, 2, etc. For Squad you can define your own Admin groups in the template and then configure this according to those groups. The order of the first and second role-group block is important. If any user is in both usergroups 1 and 2, he will receive the access for the last block. So always sort your list ascending.

