# This is my codeignitelibrary documentation #

## Exports Library ##
### Using Excel ### 
`` Function``
>excel( $data, $attributes )

`` Full usage ``

		$attributes = array(
			'sheetIndex' 			=> 0,
			'sheetTitle'			=> 'Sheet1',
			'headerColumns'			=> array(),
			'headerColumnStart'		=> 'A',
			'headerRowStart'		=> 1,
			'cellValueKeys'			=> array('id', 'code'),
			'dataColumnStart'		=> 'A',
			'dataRowStart'			=> 2,
			'fileNamePrefix'		=> 'Export_',
			'dateFormat'			=> 'Y-m-d_H-i-s', 
			'passwordProtected'		=> true,
			'workbookPassword'		=> '1234567890',
			'sheetPassword'			=> '1234567890'
		);

		$this->exports->excel( $data, $attributes );
