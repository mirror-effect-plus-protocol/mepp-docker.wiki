1. Install dependencies
  ```shell
  computer:mepp user$ pipenv install
  ```

2. Prepare the database

  ```shell
  computer:mepp user$ pipenv shell
  (mepp) computer:mepp user$ python manage.py migrate
  ```

3. In development environ, populate database.

  ```shell
  computer:mepp user$ pipenv shell
  (mepp) computer:mepp user$ python manage.py mock_data
  ```
    
  _Notes: The DB must be empty prior to run the management command.  
  If you already have a DB, please delete it first (i.e.: `rm .vols/db.sqlite3`), run `migrate` then `mock_data`._

4. Start Django development server

  ```shell
  computer:mepp user$ pipenv shell
  (mepp) computer:mepp user$ python manage.py runserver_plus 0:8000
  ```

  _Notes: a `.env` file must be created to pass environment variables to both development servers (see [.env.sample](./.env.sample))_