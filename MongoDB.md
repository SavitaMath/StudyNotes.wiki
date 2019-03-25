1. No Schema : no tables,rows,columns, no relations between tables
2. Single document write scope: lives in collection but updating one at a time. any locking will be simpler, will not extend to collections and there are no relationships to extend. locking will be much faster.
3. Eventually consistency
4. Capped Collection: have fixed size. automatically overrieds if full as it is fixed size, so does not have overhead of allocating spaces.
5. Fast

<b>Installation And StartUp</b>
Its an open source, written in c++, download from mongodb.org

It uses BSON similar to json to store documents.

### MongoDB with MVC:

**MongoClient :**
properties:settings (max no of connections,timeup,ssl)
methods:GetServer and have 3 overload methods.
connectionstring : mongodb://localhost;

**MongServer:** will be deprecated in future.
mongoserver settings are inherited from settings from mongoclient.
properties:settings
methods:DatabaseExists, DropDatabase, GetAllSErvers,GetDatabase(3 overaloads), GetDatabaseNames

**MongoDatabase:**
CollectionExists, CreateCollection, Drop,DropCollection,GetCollection<TDefaultDocument>, GetCollectionNames,GetGridFS,RenameCollection

BsonDocument is derived from BSON libarary which has BsonDocument having Bson data types.

