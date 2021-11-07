Welcome to the indexeddb-promise wiki!

```javascript
    class DB extends IndexedDBModel.Model {
        //@overrides default method
        get config() {
          return {
            version: 1,
            databaseName: 'myNewDatabase',
            tableName: 'myNewTable',
            primaryKey: {
              name: 'id',
              autoIncrement: false,
              unique: true,
            },
            initData: [],
            structure: {
              username: { unique: false, autoIncrement: false },
              password: { unique: false, autoIncrement: false },
              createdAt: { unique: false, autoIncrement: false },
              updatedAt: { unique: false, autoIncrement: false },
            },
          };
        }
      }

      const db = new DB();

      // add a new record
      db.insert({
        id: Math.random() * 10,
        username: 'admin',
        password: 'nimda',
        createdAt: new Date(),
        updatedAt: new Date(),
      })
        .then(function () {
          console.info('Yay, you have saved the data.');
        })
        .catch(function (error) {
          console.error(error);
        });

      // Get all results from the database
      db.selectAll().then(function (results) {
        console.log(...results);
      });
```