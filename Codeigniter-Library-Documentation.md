# This is my codeignitelibrary documentation #

## Exports Library ##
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

_**F_ull code usage**

    $attributes = array(
		'sheetIndex' 			=> 0,
		'sheetTitle'			=> 'My First Sheet',
		'headerColumns'			=> array('Product ID', 'Product Name', 'Product Description', 'Product Price'),
		'headerColumnStart'		=> 'A',
		'headerRowStart'		=> 1,
		'cellValueKeys'			=> array('id', 'name', 'description', 'price'),
		'dataColumnStart'		=> 'A',
		'dataRowStart'			=> 2,
		'fileNamePrefix'		=> 'Export_',
		'dateFormat'			=> 'Y-m-d_H-i-s', 
		'passwordProtected'		=> true,
		'workbookPassword'		=> '1234567890',
		'sheetPassword'			=> '1234567890'
    );

    $this->exports->excel( $data, $attributes );
