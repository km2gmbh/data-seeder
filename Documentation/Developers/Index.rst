.. include:: /Includes.rst.txt

..  _developers:

==========
Developers
==========

This extension can be extended in multiple places.

.. card-grid::
  :columns: 1
  :columns-md: 2
  :gap: 4
  :class: pb-4
  :card-height: 100

    .. card:: :ref:`Events <developers_events>`

      List of events provided by the extension.

    .. card:: :ref:`Operations <developers_operations>`

      Build new operations that can be run before or after data seeding.

    .. card:: :ref:`Loaders <developers_loaders>`

      Register new loaders for loading seeding data.

    .. card:: :ref:`Processors <developers_processors>`

      Register new processors for processing seeding data.

    .. card:: :ref:`Property Converters <developers_property_converters>`

      Register new property converters.

..  toctree::
    :hidden:
    :maxdepth: 2
    :titlesonly:

    Events/Index
    Operations/Index
    Loaders/Index
    Processors/Index
    PropertyConverters/Index
