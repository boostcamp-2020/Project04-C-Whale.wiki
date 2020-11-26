# Trouble Shooting

# Contents

- [Task, Class vs Struct](#task,-class-vs-struct)
- [UICollectionViewDropDelegate wrong destination index path in dropSessionDidUpdate](uicollectionviewdropdelegate-wrong-destination-index-path-in-dropsessiondidupdate)
- [Drag and Drop with DiffableDataSource](drag-and-drop-with-diffabledatasource)
- [CollectionViewListCell Customizing](#collectionviewlistcell-customizing)
- [Xcode 빌드가 되지 않을 때](#xcode-빌드가-되지-않을-때)

---

> Nov 19, 2020 

### Task, Class vs Struct

- 이슈: 할 일이 되는 `Task` 를 Struct 로 할 것인가, Class로 할 것인가.
- 결론: Task는 `Class` 로 사용하기로 결정
- 이유
    - Task는 하위에 또 Task를 두는 트리구조로 이루어져 있는데, Struct로 할 경우 하나만 변경해도 전체를 다 변경해줘야 하는 문제가 있음.
    - 또 Task는 하나의 프로젝트 뿐 아니라 기간, 라벨 등에 의해 여러 부분에서 사용됨. 따라서 계속 복사하기보다 참조 형태로 관리하는 것이 효율적이라고 판단함.
    - 순서를 변경해줄 때 parent와 children의 변경이 빈번히 일어나기 때문에 참조를 통해 관리할 수 있는 class가 더 적합하다고 판단.

### UICollectionViewDropDelegate wrong destination index path in dropSessionDidUpdate

```swift
func collectionView( _ collectionView: UICollectionView, dropSessionDidUpdate session: UIDropSession,
    withDestinationIndexPath destinationIndexPath: IndexPath?)
    -> UICollectionViewDropProposal 
```

위 함수는 cell을 drag할때 cell의 drag위치가 변경할 때 마다 collectionview 내의 cell위치를 'proposal'하는 역할을 하고 있으며 destinationIndexPath는 cell이 위치하는 indexPath를 의미한다.

- 이슈: destinationIndexPath가 다른 위치로 가도 같은값을 유지하거나 가끔 바뀌거나 움직임에 맞지 않는 값을 출력한다.
- 결론: session.location을 통해 정확한 destination indexpath를 알아낸다.

```swift
		// Calculating location in view
    let location = session.location(in: collectionView)
    var correctDestination: IndexPath?
    // Calculate index inside performUsingPresentationValues
    collectionView.performUsingPresentationValues {
        correctDestination = collectionView.indexPathForItem(at: location)
    }
```

- 이유
    - UIKit의 버그라는 의견..
    - collectionView 안에서의 상대적인 index path를 구한다.
    - Apple Developer 문서 정의
        - performUsingPresentationValues(_:)
        Execute actions on the current object using index paths that are relative to the presentation layer of that object.

> Nov 20, 2020 

# Drag and Drop with DiffableDataSource

## 1. reorder Accessory 없이 reorder 하기

- 이슈
    - DiffableDataSource에서 감사하게도 reorder 기능을 제공해주지만 예제를 보면 reorder accessory를 이용해서만 옮길 수 있게 되어있다.
    - 없이 그냥 셀을 바로 할 수는 없을까??
- 결론
    - 기존의 CollectionView에서 사용하던 방식 대로 `UICollectionViewDragDelegate` 와 `UICollectionViewDropDelegate` 를 구현하면 적용할 수 있다!
    - reorder 되고 나면 dataSource의 `reorderingHandlers` 도 불리는 것을 확인
- 이유
    - 작업 셀이 접히고 펼쳐지는 기능이 필요한데 reorder 악세사리까지 같이 있으면 별로 예쁘지가 않고 불편해서, 기존의 방식처럼 셀을 직접 드래그 해서 옮길 수 있는 방법을 찾아 봄
- Reference
    - 

## 2. subItem reoder 하기

- 이슈
    - iOS14에 `NSDiffableDataSourceSectionSnapshot` 가 등장했다. 덕분에 subItem을 손쉽게 구현할 수가 있게 되었는데... 이걸 reorder 하려면 어떻게 해야할까?
        - 물론 Diffable은 너무 Hot하기 때문에 별다른 처리를 해주지 않아도 잘 동작하는 것 `처럼` 보인다.
        <img src="https://user-images.githubusercontent.com/23303023/100370588-d937f100-3049-11eb-96ed-350fb145aacd.gif" width="20%" />

        - 하지만 문제는 이렇다.
        `완성할 수 있겠지?` 셀의 subItem이 밖으로 나왔으면 `완성할 수 있겠지?` 에 있던 서브아이템이 사라져야 하는데 그렇게 되지 않는다...
        - 보이기에는 `완성할 수 있겠지?` 밑에 cell들이 들어가 있는 것처럼 보이지만 
        diffable은 현재 보이는 셀들을 모두 펼쳐서 1차원 배열로 관리하는 것 같다.
        따라서 단순히 `hehehe2` 셀을 이동시키면 이 셀의 parent가 되는 `완성할 수 있겠지?` 셀은 변화가 없다고 판단하는지 제거되지 않는다 ㅠ


         <img src="https://user-images.githubusercontent.com/23303023/100370545-c9b8a800-3049-11eb-8a56-348d06e50ac3.png" width="60%" />

## CollectionViewListCell Customizing

- 이슈
    - `CollectionViewListCell` 을 사용할 때 **cell 이 아니라**, 셀 안의 **체크버튼** 이 클릭 됐을 때를 감지하고 싶다.
- 결론
    - 기본 `defaultContentConfigure`를 사용해서는 셀 안의 image가 선택됐을 때를 감지할 수 있는 이벤트는 따로 없는 것으로 확인됨

        → 따라서 custom 필요

    - 우선 Custom 까지는 해서 원하는 결과는 얻었으나 contentView의 layout을 잡는 과정에서 warning은 해결하지 못함 ㅠㅠ
        - ContentView의 width는 22인데 버튼이 30이라 제대로 잡을 수가 없다는 워닝으로 보인다...
        - contentView의 레이아웃은 CollectionViewListCell에서 잡아주는 것 같은데 어찌 할 방법을 모르겠다. 보여지는 레이아웃에는 문제가 없어보긴 하는데.. 나중에 수정해보는걸로...😥

        <img src="https://user-images.githubusercontent.com/23303023/100370539-c7564e00-3049-11eb-970e-6365116a514b.png" width="40%"/>

- 해결과정
    - `UIContentConfiguration` 를 커스텀 하려면 2가지가 필요하다.
        1. UIContentConfiguration를 상속받은 `CustomContentConfiguration`
            - 2가지 메소드를 필수로 구현해줘야 한다.

            ```swift
            // 밑에 필수로 구현해줄 CustomContentView를 return 해준다.
            func makeContentView() -> UIView & UIContentView 

            // ListCell의 updateConfiguration(using state:)에서 state를 전달받아
            // 자기 자신을 세팅한다. 
            func updated(for state: UIConfigurationState) -> Self
            ```

        2. ContentConfiguration의 뷰가 되어줄 UIView & UIContentView를 상속받은 `CustomContentView`
            - configuration을 전달받아 뷰를 세팅하고 뷰의 레이아웃을 잡는다.

            ```swift
            init(configuration: TaskContentConfiguration) {
                super.init(frame: .zero)
                setupViews()
                apply(configuration: configuration)
            }
            ```

    - PS
        - 다시보니 Modern collectionView 예제에 Custom Cell 하는 예제도 있다...
        - 이건 configuration을 custom하지 않고 default를 그대로 사용하고 여기의 contentView에 직접 뷰를 붙여서 작업하는 방식으로 보인다. 이렇게 하면 레이아웃 워닝 없이 할 수 있으려나... 나중에 더 참고해서 개선해보기...

### Reference

- [UICollectionView List with Custom Cell and Custom Configuration](https://www.notion.so/D-f1d2563621db4baaaf820c61ceeb28d5)
- [https://github.com/LeeKahSeng/SwiftSenpai-UICollectionView-List](https://github.com/LeeKahSeng/SwiftSenpai-UICollectionView-List)

> Nov 24, 2020 

## Xcode 빌드가 되지 않을 때

cmd+R 이 먹히지 않고, xcode에서 실행 버튼을 클릭하면 success는 뜨지만 아무런 반응도 일어나지 않는다.

`project.pbxproj` 파일에서 앱 관련 reference가 지워져서 생긴 문제였다. 

프로젝트 파일에서 아래 PBXFileReference section 주석 밑에 다음 프로젝트 레퍼런스를 추가시켜주면 해결된다.

```swift
/* Begin PBXFileReference section */
4C3F5657256B80B4006D7C9F /* HalgoraeDO.app */ = { isa = PBXFileReference; explicitFileType = wrapper.application; includeInIndex = 0; path = HalgoraeDO.app; sourceTree = BUILT_PRODUCTS_DIR; };

```

## 데이터 동기화

### Reference

- [Syncing a Core Data Store with CloudKit](https://developer.apple.com/documentation/coredata/mirroring_a_core_data_store_with_cloudkit/syncing_a_core_data_store_with_cloudkit)
    - cloudkit의 동작 방식 참고하기

## 🛠stackoverflow

UIBezierPath on collectionview

cell 내부에 collectionview를??? 

alpha = 0 일때 button action

textview autoheight

- 드래그앤드랍 좌표에 따른 라인 생성 예제