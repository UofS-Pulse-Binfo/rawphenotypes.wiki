See the README for general information about features and dependencies.

## Installation

In order to install this module you must first install all of the dependencies. Libraries are expected to be located within the [your drupal site]/sites/all/libraries directory as specified by the [Libraries API](https://www.drupal.org/docs/7/modules/libraries-api/installing-an-external-library-that-is-required-by-a-contributed-module). Once dependencies are met, this module is installed in the same manner as other Drupal modules.

## Configuration
This module requires the typical configuration of user permissions, as well as, a administration of phenotyping projects, traits and users. Both will be described below.

### User Permissions

This module provides two permission checkboxes on the Drupal User Permission page (Administration Toolbar > People > Permissions). 

[[images/rawphenotypes.screenshot2.png]]

The first provides access to the summary, upload and instructions pages whereas the second provides access to the download page. I suggest creating two roles (e.g. "Phenotype Access" and "Phenotype Download"), each with one permission to allow you to specify that some users can upload the data but not download it.

**NOTE: These permissions alone do not allow a user to upload/download data. They need this permission in addition to being added to a given Phenotyping project through the Raw Phenotypes "Manage Projects" administrative UI.**

### Creating Phenotyping Projects
To manage projects, click on the configure link to the right of Raw Phenotypes on the module page and then click on "Manage Projects". This module uses existing Tripal/Chado Projects as a base and then provides an administrative interface for assigning essential and/or optional traits and users to a pre-existing project. Thus, to add a project to the various raw phenotypes pages, you go to "Manage Projects", select an existing Tripal/Chado project from the dropdown and click "Create Project".

[[images/rawphenotypes.screenshot1.png]]

**NOTE: This will not create a new Tripal/Chado project, nor will it visibly alter the existing Tripal Project node. All it will do is add an internal record that this project will have raw phenotypic data and should be made available through the Raw Phenotypes "Manage Projects" configuration page.**


