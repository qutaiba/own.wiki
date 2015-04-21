* Run all Tests:

`/home/qutaiba/.composer/vendor/bin/codecept run`

You need to run this command from where your bootstrap configuration file lies in Yii2 case it will from inside _/advanced/tests/codeception/frontend_.

* Run Single Test:

`/home/qutaiba/.composer/vendor/bin/codecept run functional functional/LoginCept.php`

From the same path, _/home/qutaiba/.composer/vendor/bin/codecept_ is where codeception is.
_functional_ is the name of the suite the file name is usually _functional.suite.yml_ but just the part without _suite.yml_ is used 
_functional/LoginCept.php_ the path to the test that you want to run

 