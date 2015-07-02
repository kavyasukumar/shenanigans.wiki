A blueprint can be thought of as a parameterized project template stored in a git repository. 

When a blueprint is added to Autotune, Autotune clones the git repo and allows the users create projects from the blueprint and plug in data.

## Required files
For Autotune to recognize a repo as a blueprint, it must contain the following files in addition to its own code

| File Name                                                 | Purpose                                                                                                                                                              |
|-----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [[ autotune-config.json| File-info:-autotune-config.json]]| This JSON file provides important metadata about your blueprint to Autotune including title, description, thumbnail image and the inputs required by your blueprint. |
| [[ autotune-build| File-info:-autotune-build]]            | This file tells Autotune how to build your blueprint project. It also makes the project configuration data available to your blueprint.                              |
| `embed.txt`                                               | This is not necessarily a file. The url path `\embed.txt` on your project should return the embed code for the blueprint.                                            |

## Tutorial

Follow this [[step-by-step guide| Blueprint-tutorial-(Step-1):-Intializing-your project]] to create your first blueprint.

## Example

Check out the [[list of blueprints|Example-blueprints]].

## Supported languages

Autotune, in its current version, supports blueprints written in ruby.

[Python](https://github.com/voxmedia/autotune/issues/55) and [NodeJs](https://github.com/voxmedia/autotune/issues/56) blueprint support are on the backlog.