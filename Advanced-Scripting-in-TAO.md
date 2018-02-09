<!--
created_at: 2018-02-09
tags:
  Scripting:
    - "Writing Scripts"
--> 

> This article explains how to create advanced scripts within TAO.

## A simple Example

```php
<?php
/**
 * A simple Script Tool using the abstract ScriptAction class.
 *
 * It's eay as implementing 3 methods: provideOptions(), provideDescription(), run().
 * Under the hat, it extends the well known oat\oatbox\extension\AbstractAction so
 * ScriptAction based scripts are still __invokable()!
 *
 * Optionally, you can implement a 4th method provideUsage() which enables you to automatically
 * display help about the usage of the script in a nice looking format.
 *
 * As usual, return a Report to end your script.
 */
namespace oat\myExtension\scripts\tools

use oat\oatbox\extension\script\ScriptAction;
use common_report_Report as Report;

class MyScript extends ScripAction
{
    protected function provideOptions()
    {
        return [
            'myStringOption' => [
                'prefix' => 's',
                'longPrefix' => 'myString',
                'required' => true,
                'description' => 'A string'
            ],
            'myIntegerOption' => [
                'prefix' => 'i',
                'longPrefix' => 'myInteger',
                'required' => false,
                'cast' => 'integer',
                'defaultValue' => 0,
                'description' => 'An integer'
            ],
            'myFlag' => [
                'prefix' => 'f',
                'longPrefix' => 'myFlag',
                'description' => 'A flag'
            ]
        ];
    }

    protected function provideDescription()
    {
        return 'Example - My Dummy Script';
    }

    protected function run()
    {
        // Retrieve mandatory option 'myString'.
        $myString = $this->getOption('myString');
        
        // Retrieve non-mandatory option 'myInteger'. Defaults to 0 if not provided. 
        $myInteger = $this->getOption('myInteger');

        // Determine wheter flag 'myFlag' is provided.
        $myFlag = $this->hasOption('myFlag');

        // Do some stuf...
        // ...
        // ...
        
        // And return a Report!
        return new Report(
            Report::TYPE_SUCCESS,
            'Thanks for using myScript!'
        );
    }

    protected function provideUsage()
    {
        // Overriding this method is option. Simply describe which option prefixes have to
        // to be used in order to display the usage of the script to end user.
        return [
            'prefix' => 'h',
            'longPrefix' => 'help',
            'description' => 'Prints a help statement'
        ];
    }
}
```