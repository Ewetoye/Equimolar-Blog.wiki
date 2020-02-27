### Setting-up
1. cd into the folder, on windows something like
    >C:\Users\Ewetoye Ibrahim>> `cd C:\path to the folder\Equimolar-Blog`

2. [Optional] Create a virtual environment and activate it
3. Install the requirement file: `python -m pip install requirement.txt`
4. [Optional] If you have change the database to something else other than sqlite3 configured, you should first make sure that the database exist, even if blank. But it is well-known that this is not required for sqlite3 databases as it will be created on the fly if not found at the specified location

**Test mode:**

5. Setup the database. something like:
    >C:\path to the folder\Equimolar-Blog>> `python create_db.py`

    *Note: this should only be done on a test database; Never run this on procuction database!!!*

    This step creates all the tables in the model; create the three rights (Authour, Editor, and Registrar); adds four dummy users:

    <table>
        <thead>
            <th>Username</th>
            <th>Email</th>
            <th>Password</th>
            <th>Rigth(s)</th>
        </thead>
        <tbody>
            <tr>
                <td>Authour User</td>
                <td>authour@example.com</td>
                <td>password</td>
                <td>Authour</td>
            </tr>
            <tr>
                <td>Editor User</td>
                <td>editor@example.com</td>
                <td>password</td>
                <td>Editor</td>
            </tr>
            <tr>
                <td>Registrar User</td>
                <td>registrar@example.com</td>
                <td>password</td>
                <td>Registrar</td>
            </tr>
            <tr>
                <td>Owner User</td>
                <td>owner@example.com</td>
                <td>password</td>
                <td>Authour, Editor, Registrar</td>
            </tr>
        </tbody>
    </table>
    As such, the create_db.py file should be run on a production database, as it will create the afore-mentioned usersin the database.

6. Start the app from the command prompt: `python run.py`
    Now, your blog should be live at 127.0.0.1:5000

    
**Production mode:**
There are two basic ways here: set the environment variable or type into run.py directly:
1. Set the env variable:  
`set CONFIG_NAME=production`  
`set FLASK_APP=run.py`  
`flask run`

2. Hardcode directly into run.py:  
    * Open run.py  
    * Edit the third line.  
        from

            app = create_app(os.getenv('CONFIG_NAME', default='default'))

        to

            app = create_app('production')

    * Do `python run.py`

### Creating an article
Visit /writter endpoint. e.g `localhost:5000/writter`

### Editing an article
Visit the article, if you are either the one who posted the article or you have an Editor right, you will get to see an edit button at the top of article, click it and edit as needed.