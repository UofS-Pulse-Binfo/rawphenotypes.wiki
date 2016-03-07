During upload the file is validated using a number of tests including general "Is this an excel file?", as well as, "Do all the germplasm in the file already exist in the chado.stock table?". Validation tests are provided via a Drupal hook meaning you can add your own data-specific tests. **This tutorial will show you how to add your own tests.**

## 1. Describe your test(s) to Raw Phenotypes.

In Drupal-lingo, this is where you implement hook_rawpheno_validators() which just means to create a function with that name except replace the word hook with the name of your module (in this example, mymodule). This hook is used to tell the rawpheno module about any validation you want done on the file being uploaded. It's a hook to allow custom modules to add organization-specific validation as needed. To see another example, look at rawpheno_rawpheno_validators() in rawpheno/includes/rawpheno.validation.inc.

    /**
     * Implements hook_rawpheno_validators().
     */
    function mymodule_rawpheno_validations() {
      $validators = array();

      // Each entry in the $validators array is a single test done on the file.
      // The key you give to your validator should be unique and is a machine name for your test.
      $validators['myspecialtest'] = array(
        // The label is shown to the user when validating their file. It should be very biologist friendly
        // and descriptive of the test being completed. If your test passes there will be a checkmark in
        // front of this label and otherwise a red X.
        'label' => 'Is this file extra-special?',
        // The scope tells rawpheno what you want your test applied to. Currently, approved scopes are
        // file (checks like is this an excel file), header (checks pertaining to the header), and
        // all (checks pertaining to the data in the file).
        'scope' => 'all',
        // This is an optional key and if it exists, the test will only be run on the specified headers.
        // NOTE: This is the name of the header not including units specified in (brackets) and case is important.
        'headers' => array('Plot','Entry','Name','Rep','Location'),
        // This is where you specify the name of the function you would like to use to generate additional
        // helpful messages to the user if your test fails. If you don't feel the need to provide
        // additional help then you can set this to NULL
        'message callback' => 'validator_XXXX_generate_msg',
        // This is where you specify the name of the function you would like to use to validate a given
        // cell (scope=all), header (scope=header) or drupal file object (scope=file).
        'validation callback' => 'validator_XXXX_validate_cell',
        // RULE OF THUMB: I usually name the two functions above as specified with the XXXX replaced
        // with the machine name of the test.
      );

      return $validators;
    }

## 2. Implement the validation function specified in step #1.

The parameters passed to this function are dependant upon the scope specified in step #1.

### Scope: file
    /**
     * A single sentence describing your test to programmers.
     *
     * @param $file
     *   A drupal managed_file object describing the uploaded spreadsheet.
     * @return
     *   TRUE if the file has a measurements tab; FALSE otherwise.
     */
    function validator_XXXX_validate_file($file) {
      // Do your validation here.
      // return TRUE/FALSE if the test passed or failed.
      // if the test failed and you would like additional information to use in the message
      // callback then pass back an array of information.
    }

## Scope: header
    /**
     * A single sentence describing your test to programmers.
     *
     * @param $header
     *   An array containing the header.
     *
     * @return
     *   TRUE if it passed validation; FALSE otherwise.
     */
    function validator_XXXX_validate_header($header) {
      // Do your validation here.
      // return TRUE/FALSE if the test passed or failed.
      // if the test failed and you would like additional information to use in the message
      // callback then pass back an array of information.
    }

## Scope: all
    /**
     * Ensures that the type of data matches the unit.
     *
     * @param $value
     *   The value of the current cell to be validated.
     * @param $row_index
     *   The index of the current row.
     * @param $row
     *   An array containing the current row -meant to provide context if needed.
     * @param $column_index
     *   The index of the current column.
     * @param $header
     *   An array containing the header -meant to provide context if needed.
     *
     * @return
     *   TRUE if it passed validation; FALSE otherwise.
     */
    function validator_XXXX_validate_cell($value, $row_index, $row, $column_index, $header) { 
      // Do your validation here.
      // return TRUE/FALSE if the test passed or failed.
      // if the test failed and you would like additional information to use in the message
      // callback then pass back an array of information.
    }

## 3. Implement the message function specified in step #2.
This function is called when the validation is being shown to the user. If your test failed then this function will be provided with an array as follows:

    $error_info = array(
      // The key of the base array is the column name with (units) removed.
      // It specifies which columns errors were found in.
      'Plot' => array(
        // The key of the nested array is the row number (this starts at 1).
        // It specifies which rows errors were found in the given column.
        // The value is based on what you returned from your validate function
        '251' => $value,
        // For example, if you passed back TRUE/FALSE then this will just be the
        // row number repeated.
        '251' => '251',
        // But if you passed back an array of information then that array, untouched
        // will be $value.
      ),
    );

Okay, now you have an idea what you are dealing with, implement the message callback specified. Notice that Raw Phenotypes expects you to return an array of messages which it will nest as a list underneath your validation step.

    /**
     * Provide more useful messages to the user for if validation failed.
     *
     * @param $error_info
     *   Whatever information was returned from the validation callback indexed first by
     *   column name and then by row number.
     * @return
     *   An array of human-readable messages to the user telling them exactly what failed validation.
     */
    function validator_required_info_generate_msg($error_info) {
      $messages = array();
  
      // This is where you generate your message. I suggest returning one message per column
      // using a simple foreach loop.
  
      return $messages;
    }