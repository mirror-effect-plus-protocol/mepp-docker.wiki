Welcome to the mepp-docker wiki!

## Useful commands

- Prepare the database

  ```shell
  computer:mepp user$ pipenv install
  computer:mepp user$ pipenv shell
  (mepp) computer:mepp user$ python manage.py migrate
  ```


  The database can be easily populated with the management command `mock_data`.

  ```shell
  (mepp) computer:mepp user$ python manage.py mock_data
  ```
   

    
  _Notes: The DB must be empty prior to run the management command.  
  If you already a DB, please delete it first (i.e.: `rm .vols/db.sqlite3`), run `migrate` then `mock_data`._

3. Staging / Production environment

    A docker environment 



## Commands

### Start-up script



### Manual commands

1. Development

    - Start webpack dev server

    ```shell
    computer:mepp user$ yarn dev
    ```

    or

    ```shell
    computer:mepp user$ yarn start
    ```
   
- Use 

- Build front-end assets

    ```shell
    computer:mepp user$ yarn install
    computer:mepp user$ yarn prod
    ```




    - Start Django development server

    ```shell
    computer:mepp user$ pipenv shell
    (mepp) computer:mepp user$ python manage.py runserver_plus 0:8000
    ```

    _Notes: a `.env` file must be created to pass environment variables to both development servers (see [.env.sample](./.env.sample))_

2. Staging / Production environment

    - Build front-end staging assets: **`yarn staging`**
    - Build front-end production assets: **`yarn prod`** or **`yarn build`**
    - Start docker containers: ToDo Not implemented yet