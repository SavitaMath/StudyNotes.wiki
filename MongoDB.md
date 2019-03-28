1. No Schema : no tables,rows,columns, no relations between tables
2. Single document write scope: lives in collection but updating one at a time. any locking will be simpler, will not extend to collections and there are no relationships to extend. locking will be much faster.
3. Eventually consistency
4. Capped Collection: have fixed size. automatically overrieds if full as it is fixed size, so does not have overhead of allocating spaces.
5. Fast

<b>Installation And StartUp</b>
Its an open source, written in c++, download from mongodb.org
>mongod --dbpath d:\data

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

<b>Exploring the Driver Connection Abstractions</b>
Let's look at the driver abstractions for connecting the Mongo servers. There are three primary levels of organization in Mongo. First, documents are stored in collections. The driver provides a MongoCollection type to interact with collections. Second, collections are grouped into a database. The driver provides a MongoDatabase type to interact with databases. And third, a server hosts a set of databases. Interacting with a server happens through two types at this point, MongoClient and MongoServer. 
MongoCollection returns either TdefaultDocument or BsonDocument

<b>WriteConcern</b>
inherited from MongoClient
Acknowledge write :for any modifications,wait for driver to acknowedge that operation is succeed.
Acknowledge journal commit. (Introduces further durability)

MongoClient was introduced to default the WriteConcern to acknowledged. This means, when we execute a modification operation, including insert, remove, save, and update, the driver will wait for an acknowledgement that the operation succeeded. Since Mongo uses memory mapped IO, there's still a chance that what was written to memory can be lost as the memory is only flushed to disk about once a minute. If you're using journaling server-side, the risk window drops to about 100 milliseconds or less as the journal is much more frequently flushed to disk. If you want to enhance the durability even further, you can tell the driver to wait for acknowledgement of not only the write, but a journal commit, which is triggered when the journal is flushed to disk.

new MongoClient("mongo://localhost/?journal=true")
var settings=MongoClientSettings.FromUrl(new MongoUrl(connectionString));
settings.WriteConcern.Journal(settings);

**Insert:** : returns WriteConcernResult or WriteConcertError. if writeconcern is not eanbled it will return null.

**Insert &_id :** id is required for insertion.
if not specified will generated _id generated.
if specified then it should be unique other wise it will throw exception.

**Updates can be done either by:**
1. Replace : Create whole new object. have more overhead operations compare individual modification/update
   The workflow for replacement typically involves loading a document, modifying it, and then saving it. During this time, 
   concurrency comes into play.
2. update : modify one or more fields of the object, good performance compare to replace,atomic updates 
         , schema migrations

context.Leaves.Save(Leave); save or inserts the document. returns WriteConcernResult
save method uses mongo update.
example: Leaves.Update(Query.EQ("_id",ObjectId.Parse(Leave.Id)),Update.Replace(Leave),UpdateFlags.Upsert); (UpdateFlags.Upsert : will and insert if object id is not present);

var update=Update.Set("Age",54);
var update=new UpdateBuilder().Set("age",56);

var update=Update<Person>.Set(p=>p.Age,54); //update uses builder behind the screens...shortcut to update.
var update=UpdateBuilder<Person>().Set(p=>p.Age,45);

var update=new UpdateDocument{
{ "$set",new BsonDocument{{"Age",54}}}
};

var udpate=new BsonDocument{
{ { "$set",new BsonDocument{{"Age",54}}}
}
var update=UpdateWrapper.Create(document);

Modification/update documents contain $ symbols
var modificationUpdate=Update<Rental>.Push(r=>r.Adjustments,adjustment).Set(r=>r.Price,adjustPrice.NewPrice);

generated code:
{
  "$push":{
     "Adjustments":{
         "OldPrice":"100",
          "NewPrice":"200",
           "Reason":"Chargem more !!!!"
        }
     },
   "$set":{ "Price":200.0}
}

Modify multiple documents:
documents.Insert(new BsonDocument{{"name","bob"}});
documents.Insert(new BsonDocument{{"name","jane"}});
documents.Insert(new BsonDocument{{"name","anne"}});
var query=Query.NE("name","anne");
var update=Update.Set("age",54);
documents.Update(query,update,UpdateFlags.Multi);

**Update Considerations** : 
1. documents are limited to 16 MB limit. 
  First, documents are limited to 16 MB, which is actually quite a lot of storage. Just make sure your models stay within this limit. One way to do this is to avoid unbounded arrays or other nested elements. Not only could you hit the size limit as documents grow, eventually they will outgrow their allocated storage and need to be moved on disk, which is a very slow operation and can quickly lead to fragmentation, further impacting performance. 

2. Avoid unbounded arrays.

3. Consider document growth : When creating a model, especially when working with arrays, ask yourself, is this going to continue to grow indefinitely or is there some natural limit

4. Document atomicity : Modifications to documents are only atomic per document. If you modify a set of documents through batch insertion, or a multi-update, each individual document will be updated atomically, but the whole set won't be treated as a transaction. 

**Concurrency:**
1. Stomping changes: 
It's important to be aware that if someone else changes or removes a document while we are making changes, we can end up stomping on their work. Depending on access patterns in your application, you may want to perform some sort of concurrency check before replacing a document.
2. Concurrency Checks:
   a)Version Field b) Original Document c) WriteConcerResult.DocumentsAffected.

To add concurrency checks, you'll need to use update directly to specify further query constraints. One possible way is to include a version field in a document, sort of like an etag, and then add this version as a constraint to your updates query. we'd need to pass a concurrency check regardless if we use replacement or modification updates. Concurrency checks aren't new, just make sure you've considered this.

**Atomic Find And Modify Operation** :
This allows you to make an atomic update to a single document and get the document back before or after the update.
In version 1. 9 of the driver, find and modify takes a set of find and modify args. Like update, find and modify takes a query and an update. Additionally, it takes a Sort parameter. Since find and modify only works with one document at a time, the sort is used in the event there are multiple matches, only the first document will be updated. This SortBy is a document too, and you can use the SortBy static class to create a SortBy builder just like we did with UpdateBuilder. There's an option for Upsert too. You may want to insert a document if nothing is found. This could be used to initialize a counter. The last parameter is VersionReturned, which allows you to specify whether you get the document before or after it's been updated. 
FindAndModify returns a FindAndModifyResult. This includes a BsonDocument representation of the ModifiedDocument, and then GetModifiedDocumentAs methods to deserialize it into a POCO (Plain Old CLR Objects) model.

GetModifieddocumentAs<TDocument> : deserialize to poco model.

**Remove Operation:**
Has multiple overload methods:
WriteConcerResult Remove(IMongoQuery query);
WriteConcerResult Remove(IMongoQuery query,RemoveFlags flags);
WriteConcerResult Remove(IMongoQuery query,WriteConcern writeConcern);
WriteConcerResult Remove(IMongoQuery query,WriteConcern writeConcern,RemoveFlags flags);

Remove all matching documents unless RemoveFlags:single property been used.

WriteConcerResult RemoveAll(IMongoQuery query);

uses db.Collection.remove() //this syntax is slower compare to dropCollection

These RemoveAll methods map to the remove operation with no query parameter. We've used DropCollection before, RemoveAll is very similar except it leaves collection indexes and metadata in place. However, it's much slower than drop. So, if you need to quickly remove all the documents in a collection, use drop and recreate your indexes. 

If you want to find a document and remove it atomically, you can use MongoCollection's FindAndRemove method. Behind the scenes, this is just using FindAndModify with the remove flag.

**Querying Documents** : There are several mechanisms to query documents within the. NET drive
TDefaultDocument FindOneById(BsonValue id)
TDocument FindOneByIdAs<TDocument>(BsonValue id)
FindOne,FindOneAs

**Creating Query documents**
{ "name" : {"$ne": "anne"}}

Query<Person>.NE(p=>p.name,"anne")
Query<Person>.Where(p=>p.name=="anne")
Like udpate document there is a queryDocument:
var query=new QueryDocument{{"name",new BsonDocument{{"$ne","anne"}}}};
var document=new BsonDocument{{"name",new BsonDocument{{"$ne","anne"}}}};
var query=new QueryWrapper(document);

**Query Operations **
1. Comparisions : EQ,NE,GT,LT
2. Logical : And,Or,Not
3. Element : Exists,NotExists,Type
4. Evaluation : Matches, where
5. Arrary :All, Size

Find and FindAll will return MongoCursor mapped to IEnumerator
mongCursor has few methods:
.SetSortOrder(SortBy<LeaveDetails>.Ascending(r=>r.Name)); 

Linq maps to query document
var qieru=Query<Rental>.LTE(r=>r.price,500);
Rentals.AsQueryable().Where(r=>query.Inject());

















