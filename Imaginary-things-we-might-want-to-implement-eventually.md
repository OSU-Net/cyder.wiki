####Some possibly useful exceptions

- Found in `cyder/cydns/validation.py`:

    ```text
CyAddressValueError
    This exception is thrown when an attempt is made to create/update a
    record with an invalid IP.
    ```
    ```text
InvalidRecordNameError
    This exception is thrown when an attempt is made to create/update a
    record with an invalid name.
    ```
    ```text
RecordExistsError
    This exception is thrown when an attempt is made to create a record
    that already exists.  All records that can support the
    unique_together constraint do so. These models will raise an
    IntegretyError. Some models, ones that have to span foreign keys to
    check for uniqueness, need to still raise ValidationError.
    RecordExistsError will be raised in these cases.
    ```
    ```text
An AddressRecord is an example of a model that raises this Exception.
    ```