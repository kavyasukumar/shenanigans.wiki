This file in the blueprint's repo provides important data about the blueprint to Autotune.

### Blueprint Metadata

|      Field     | Required |       Type       | Purpose                                                                                                                                                                  |
|:--------------:|:--------:|:----------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     `name`     |   true   |      string      | Blueprint name. <br/>Displayed in various places including `projects` page                                                                                               |
| `instructions` |   false  |     markdown     | Instructions for users making projects from the blueprint.<br/>Displayed on the sidebar of the `projects` page                                                           |
|     `type`     |   true   |      string      | Blueprint and project type.<br/> Used in the type filter on the `blueprints` and `projects` pages.                                                                       |
|     `tags`     |   true   | array of strings | Blueprints and Projects tags. <br/> Used to filter the projects on `projects` page.                                                                                      |
|   `thumbnail`  |   true   |      string      | Filename of the thumbnail for the blueprint<br/>Used on the `blueprint` page and `new project` page                                                                      |
|    `authors`   |   false  |       array      | Name and email of the blueprint author                                                                                                                                   |
|     `form`     | true     |       json       | This field should be a valid [Alpaca](http://alpacajs.org/docs/api/forms.html) form. Autotune uses this to generate input form for projects created form this blueprint. |
### Creating Alpaca forms

[Alpaca](http://alpacajs.org/index.html) is a library that converts JSON schemas into HTML forms. Autotune uses Alpaca for creating project input forms.

#### Sample form
[[/images/form.png]]

For instance, JSON snippet below will generate a form with a text input field and a drop down as shown in the image.

```json
{
  "schema": {
    "type": "object",
    "properties": {
      "theme": {
        "title": "Theme",
        "type": "string",
        "required": true,
        "default": "vox",
        "enum": [
          "sbnation",
          "theverge",
          "polygon",
          "racked",
          "eater",
          "vox"
        ]
      },
      "message": {
        "title": "Message",
        "type": "string",
        "required": false
      }
    }
  },
  "options": {
    "fields": {
      "theme": {
        "type": "select",
        "optionLabels": [
          "SBNation",
          "The Verge",
          "Polygon",
          "Racked",
          "Eater",
          "Vox"
        ]
      },
      "message":{
          "helper": "Add message to be displayed here."
      }
    }
  }
}
```

### Form builder

Autotune, conveniently, provides a form builder for creating forms for your blueprints. You can access it at
<http://[AUTOTUNE_LOCATION]/blueprints/[BLUEPRINT_NAME]/builder>

[[/images/formbuilder.gif]]

Changes to the JSON on the right will be reflected on the form on the left immediately.