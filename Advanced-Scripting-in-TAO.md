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
 */
namespace oat\myExtension\scripts\tools

use oat\oatbox\extension\script\ScriptAction;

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
            'help' => [
               'flag' => true,
               'prefix' => 'h',
               'longPrefix' => 'help',
               'required' => false 
            ]
        ];
    }
}
```