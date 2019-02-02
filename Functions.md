* init()
* quit()

## Misc
* selectDatabase( wNumber )
* exists( wKey )

## Keys
* keyGet( wKey )
* keysGetFromPattern( wPattern )
* keyGetDeJSON( wKey )
* keyDel( wKey )
* keySet( wKey , wVal )
* keySetIfNotExists( wKey , wVal )
* keySetMulti( wArgs )
* keyGetMulti( ...args )
* increment( wKey )
* decrement( wKey )

## Lists
* listGetFull( wKey )
* listGetLength( wKey )
* listTrim( wKey , wStart , wEnd )
* listGetByIndex( wKey , wIndex )
* listSetFromArray( wKey , wArray )
* listSetFromArrayBeginning( wKey , wArray )
* listLPOP( wKey )
* listLPUSH( wKey , wValue )
* listRPOP( wKey )
* listRPUSH( wKey , wValue )

## Sets
* setGetFull( wKey )
* setLength( wKey )
* setIsMember( wSetKey , wMemberKey )
* setAdd( wKey , wValue )
* setRemove( wKey , wValue )
* setRemoveMatching( wSetKey , wMatchKey )
* setGetRandomMembers( wKey , wNumber )
* setPopRandomMembers( wKey , wNumber )
* setSetFromArray( wKey , wArray )
* setSetDifferenceStore( wStoreKey , wSetKey , wCompareSetKey )
* setStoreUnion( wStoreKey , wSetKey1 , wSetKey2  )

## Hashes
* hashSetMulti( ...args )
* hashGetAll( wKey )

## Extras
* deleteMultiplePatterns( wKeyPatterns )
* previousInCircularList( wKey )
* nextInCircularList( wKey )
* setAddArrayWithFilter( wDestinationKey , wFilterSetKey , wArray )