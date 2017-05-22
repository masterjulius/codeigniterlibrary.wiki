# This is my codeignitelibrary documentation #

## Exports Class ##
### Using Excel ### 

**Description**

Exporting dynamic datas into excel spreadsheet with customize options you will see below. This method uses the [PHPExcel](https://github.com/PHPOffice/PHPExcel) library.

**Method**

>excel( $data, $attributes )

**Parameters**
* $data

    (array/object) (required) The data to be exported.

    Default: _None_ 

* $attributes

    (array) (optional) The options for customizing the file to be exported. The list of arguments is listed below after this line.

    **Arguments**

    * 'sheetIndex' - The index position of the active sheet.
    
        Default: _0_

    * 'sheetTitle' - The sheet title/name of the current active sheet.
    
        Default: _'My First Sheet'_

    * 'headerColumns' - (array) (required) The names to be assigned in the header columns.
    
        Default: _none_

    * 'headerColumnStart' - (string) The column name to start with.
    
        Default: _'A'_

    * 'headerRowStart' - The row number (starting from number 1 and not number 0) to start with.
    
        Default: _2_

**Full code usage**

    $attributes = array(
		'sheetIndex' 			=> 0,
		'sheetTitle'			=> 'My First Sheet',
		'headerColumns'			=> array(),
		'headerColumnStart'		=> 'A',
		'headerRowStart'		=> 1,
		'cellValueKeys'			=> array(),
		'dataColumnStart'		=> 'A',
		'dataRowStart'			=> 2,
		'fileNamePrefix'		=> 'Export_',
		'dateFormat'			=> 'Y-m-d_H-i-s', 
		'passwordProtected'		=> false,
		'workbookPassword'		=> '1234567890',
		'sheetPassword'			=> '1234567890'
    );

    $this->exports->excel( $data, $attributes );
