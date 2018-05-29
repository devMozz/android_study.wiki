## Paging library components
![](https://codelabs.developers.google.com/codelabs/android-paging/img/511a702ae4af43cd.png)

* **PagedList** - 비동기적으로 페이지에서 데이터를로드하는 컬렉션. PagedList를 사용하여 정의한 소스에서 데이터를 로드하고 RecyclerView를 사용하여 UI에 쉽게 표시 할 수 있습니다.

* **DataSource and DataSource.Factory** - DataSource는 데이터의 Snapshots을 PagedList에 로드하기 위한 기본 클래스입니다. DataSource.Factory는 DataSource를 생성합니다.

* **LivePagedListBuilder** - DataSource.Factory와 PagedList.Config를 기반으로 LiveData<PagedList>를 빌드합니다.

* **BoundaryCallback** - PagedList가 사용 가능한 데이터의 끝에 도달하면 신호를 보냅니다.

* **PagedListAdapter** - RecyclerView의 PagedLists에서 페이징 된 데이터를 표시하는 RecyclerView.Adapter.PagedListAdapter는 페이지가로드 될 때 PagedList 로드 콜백을 수신하고 DiffUtil을 사용하여 새 PagedList를 수신 할 때 세밀한 업데이트를 계산합니다.