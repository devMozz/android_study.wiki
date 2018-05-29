## Paging library components
![](https://codelabs.developers.google.com/codelabs/android-paging/img/511a702ae4af43cd.png)

* **PagedList** - a collection that loads data in pages, asynchronously. A PagedList can be used to load data from sources you define, and present it easily in your UI with a RecyclerView.
* **DataSource and DataSource.Factory** - a DataSource is the base class for loading snapshots of data into a PagedList. A DataSource.Factory is responsible for creating a DataSource.
* **LivePagedListBuilder** - builds a LiveData<PagedList>, based on DataSource.Factory and a PagedList.Config.
* **BoundaryCallback** - signals when a PagedList has reached the end of available data.
* **PagedListAdapter** - a RecyclerView.Adapter that presents paged data from PagedLists in a RecyclerView. PagedListAdapter listens to PagedList loading callbacks as pages are loaded, and uses 