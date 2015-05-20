This file in the blueprint's repo provides important data about the blueprint to Autotune.

|      Field     | Required |       type       |                          Purpose                          |                              Used in                              |
|:--------------:|:--------:|:----------------:|:---------------------------------------------------------:|:-----------------------------------------------------------------:|
| `name`         | true     | string           | Blueprint name                                            | Displayed in various places including `projects` page             |
| `instructions` | false    | markdown         | Instructions for users making projects from the blueprint | Displayed on the sidebar of the `projects` page                   |
| `type`         | true     | string           | Blueprint and project type                                | Used in the type filter on the `blueprints` and `projects` pages. |
| `tags`         | true     | array of strings | Blueprints and Projects tags                              | Used to filter the projects on `projects` page.                   |
| `thumbnail`    | true     | string           | Filename of the thumbnail for the blueprint               | Used on the `blueprint` page and `new project` page               |
| `authors`      | false    | array            | Name and email of the blueprint author                    | TKTK                                                              |