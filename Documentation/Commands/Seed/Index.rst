.. include:: /Includes.rst.txt

..  _seed_command:

============
Seed Command
============

The command :bash:`database:seed` will process the static data configured in the configuration file.

Options
=======

..  confval-menu::
    :name: confval-seed-options
    :display: table
    :type:
    :default:
    :required:

.. confval:: config
   :name: seed-config
   :required: false
   :default: seeder.yaml
   :type: string

   Path to the configuration file.
   The path can be relative to the project root, absolute or an extension path like
   :file:`EXT:my_extension/Configuration/seeder.yaml`.

.. confval:: reset
   :name: seed-reset
   :required: false
   :default: false
   :type: boolean

   When given, all tables of the database are dropped and recreated with
   :bash:`database:updateschema` before seeding data onto it.
   The folders of all configured FAL storages are emptied as well.

.. confval:: no-interaction
   :name: seed-no-interaction
   :required: false
   :default: false
   :type: boolean

   When set together with :bash:`reset` flag, no user confirmation is needed.
