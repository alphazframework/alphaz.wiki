# Model
Model are actually behavior of app.

# Creating the model
You will find model directory in `App/Models/`, All the models store here
Suppose you want create database modal thats handel database stuff
it will look like that

	<?php

	namespace App\Models;


	class Database extends \Softhub99\Zest_Framework\Model\Model
	{

	    public static function CreateDb($name)
	    {
	        $db = static::Db();
	        $db->CreateDb($name);
	        $db->Close();
	        return true;
	    }
	}

# Accessing models in Controllers
You can accesss models in following way
`\App\Models\modalname::method(param);`
So in our above example its look like
`\App\Models\Database::CreateDb('Zest_Framework');`