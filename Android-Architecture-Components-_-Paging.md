## Paging library components
![](https://codelabs.developers.google.com/codelabs/android-paging/img/511a702ae4af43cd.png)

* **PagedList** - 비동기적으로 페이지에서 데이터를 로드하는 컬렉션. PagedList를 사용하여 정의한 소스에서 데이터를 로드하고 RecyclerView를 사용하여 UI에 쉽게 표시 할 수 있습니다.

* **DataSource and DataSource.Factory** - DataSource는 데이터의 Snapshots을 PagedList에 로드하기 위한 기본 클래스입니다. DataSource.Factory는 DataSource를 생성합니다.

* **LivePagedListBuilder** - DataSource.Factory와 PagedList.Config를 기반으로 LiveData<PagedList>를 빌드합니다.

* **BoundaryCallback** - PagedList가 사용 가능한 데이터의 끝에 도달하면 신호를 보냅니다.

* **PagedListAdapter** - RecyclerView의 PagedLists에서 페이징 된 데이터를 표시하는 RecyclerView.Adapter.PagedListAdapter는 페이지가 로드 될 때 PagedList 로드 콜백을 수신하고 DiffUtil을 사용하여 새 PagedList를 수신 할 때 세밀한 업데이트를 계산합니다.

## Wrap up

`DataSource.Factory`(implemented by Room)는 `DataSource`를 만듭니다. 그런 다음 `LivePagedListBuilder`는 전달 된 `DataSource.Factory`, `BoundaryCallback `및 `PagedList `구성을 사용하여 `LiveData<PagedList>`를 작성합니다. 이 `LivePagedListBuilder` 객체는 `PagedList`객체를 생성합니다. `PagedList`가 만들어지면 동시에 두 가지 일이 발생합니다.

* LiveData는 새 PagedList를 ViewModel에 내보내고 ViewModel은 UI에 전달합니다. UI는 변경된 PagedList를 관찰하고 PagedListAdapter를 사용하여 PagedList 데이터를 표시하는 RecyclerView를 업데이트합니다. (다음 애니메이션에서 빈 칸으로 표시).
* PagedList는 DataSource에서 첫 번째 데이터 청크를 가져 오려고 합니다. DataSource가 비어있는 경우 (예 : 앱이 처음으로 시작되고 데이터베이스가 비어있는 경우) BoundaryCallback.onZeroItemsLoaded ()가 호출됩니다. 이 방법에서 BoundaryCallback은 네트워크에서 더 많은 데이터를 요청하고 응답 데이터를 데이터베이스에 삽입합니다.

![](https://codelabs.developers.google.com/codelabs/android-paging/img/a4f392ad4ae49042.png)

데이터가 DataSource에 삽입되면 새 PagedList 객체가 만들어집니다 (다음 애니메이션에서 채워진 사각형으로 표시됨). 그런 다음 새 데이터 객체는 LiveData를 사용하여 ViewModel과 UI로 전달되고 PagedListAdapter를 사용하여 표시됩니다.

![](https://codelabs.developers.google.com/codelabs/android-paging/img/e6a52e528d1c22db.png)

사용자가 스크롤하면 PagedList는 DataSource가 더 많은 데이터를 로드 하도록 요청하여 데이터베이스에서 다음 데이터 청크를 쿼리합니다. PagedList가 DataSource에서 사용 가능한 모든 데이터를 호출하면 BoundaryCallback.onItemAtEndLoaded()가 호출됩니다. BoundaryCallback은 네트워크에서 데이터를 요청하고 응답 데이터를 데이터베이스에 삽입합니다. 그런 다음 새로 로드 된 데이터를 기반으로 UI가 다시 채워집니다.

![](https://codelabs.developers.google.com/codelabs/android-paging/img/576f0df1cc74cb0a.png)
