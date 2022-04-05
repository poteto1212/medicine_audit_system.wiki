# クエリ検索の基本
### 1. entity

データベースの構造に特化した層

### 2. Repository

データベースアクセスに特化した層
通信担当

### 3. Service

ビジネスルール担当

#　イメージ図
![image](https://user-images.githubusercontent.com/79962572/160983983-0980dffc-c4ba-4e20-83c8-34715e228668.png)

# カスタムクエリ
```
@Repository
public interface TestuserRepository extends JpaRepository<Testuser,Integer> {
    @Query("select u from Testuser u where u.id = :id")
    List<Testuser> select_user_name(@Param("id") int id);
}
```

@Queryの引数にJPQL(sql類似の言語)を書く


# 関連したissue
https://github.com/poteto1212/medicine_audit_system/issues/16