.. include:: /Includes.rst.txt

..  _developers_operations:

==========
Operations
==========

See :ref:`Operations <configuration_operations>` for explanation an explanation what operations are used for.

Custom operations can be registered using the PHP attribute :php:`\KM2\DataSeeder\Attribute\Operation`.
Operation can not be used to manipulate seeding data. See :ref:`Events <developers_events>` for data manipulation.
However they can be used to access and manipulate variables.

.. code-block:: php
  :caption: Operation is executed before data seeding.

  <?php

  namespace MyVendor\MyExtension\Operation;

  use KM2\DataSeeder\Attribute\Operation;
  use KM2\DataSeeder\Configuration\DataTransferObject\Configuration;
  use KM2\DataSeeder\DataHandling\Node\RootNode;
  use KM2\DataSeeder\DataHandling\Variable\VariableCollection;
  use KM2\DataSeeder\Operation\OperationInterface;

  #[Operation(identifier: 'my-custom-operation', beforeDataSeeding: true)]
  class MyCustomOperation implements OperationInterface
  {
      public function run(Configuration $configuration, VariableCollection $variables, ?RootNode $rootNode): void
      {
          // $rootNode is null for operations executed before data seeding.
          echo "This operation is executed before data seeding.";
      }
  }

.. code-block:: php
  :caption: Operation is executed after data seeding.

  <?php

  namespace MyVendor\MyExtension\Operation;

  use KM2\DataSeeder\Attribute\Operation;
  use KM2\DataSeeder\Configuration\DataTransferObject\Configuration;
  use KM2\DataSeeder\DataHandling\Node\RootNode;
  use KM2\DataSeeder\DataHandling\Variable\VariableCollection;
  use KM2\DataSeeder\Operation\OperationInterface;

  #[Operation(identifier: 'my-custom-operation')]
  class MyCustomOperation implements OperationInterface
  {
      public function run(Configuration $configuration, VariableCollection $variables, ?RootNode $rootNode): void
      {
          echo "This operation is executed after data seeding.";
      }
  }
