Authenticated users are authorized in Autotune via [[ groups | Groups]] and [[roles | Groups#roles]].

## Creating groups
Autotune comes with a `Generic` group if nothing is specified. New groups are added as they are encountered during authentication.

### Initial groups
An initial list of groups and themes can be specified at `config\theme_map.yml`. 
> This should be done before data migration

```yml
---
- name: Generic
  theme: generic
- name: My News org
  theme: newsorg
```
Additional themes can be created in the UI.

To customize authorization is done by the `verify_omniauth` function in `/config/initializers/autotune.rb`.

See code [here](https://github.com/voxmedia/autotune/blob/master/rails_template.rb#L130-L144) for documentation on how to assign roles.

- To assign global roles (applicable across all themes) return an array with a role symbol. For instance, to make the user a super user, return `[:superuser]`.
- To assign a role to particular themes, return a hash in the following format - `:{role_name} => [{comma separated list of themes}]`.<br/> Eg: `:author => ['My news org']` or `:editor => ['My news org', 'Generic']`.

