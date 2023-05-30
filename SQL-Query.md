## N+1 Query

The N+1 query problem happens when the data access framework executes N additional SQL statements to fetch the same data that could have been retrieved when executing the primary SQL query.

The larger the value of N, the more queries will be executed and the larger the performance impact. And, unlike the [slow query log](#slow-query-log) that can help you find slow-running queries, the N+1 issue won’t be spotted because each individual additional query runs sufficiently fast to not trigger the slow query log.

The problem is executing a large number of additional queries that, overall, take sufficient time to slow down response time.

Let’s consider we have the following `post` and `post_comments` database tables which form a one-to-many table relationship:

![N+1 Query](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/f4674cc6-aa57-439f-a2f5-f78209d9939a)

We are going to create the following 4 `post` rows:

```sql
INSERT INTO post (title, id)
VALUES ('High-Performance Java Persistence - Part 1', 1)
  
INSERT INTO post (title, id)
VALUES ('High-Performance Java Persistence - Part 2', 2)
  
INSERT INTO post (title, id)
VALUES ('High-Performance Java Persistence - Part 3', 3)
  
INSERT INTO post (title, id)
VALUES ('High-Performance Java Persistence - Part 4', 4)
```

And, we will also create 4 `post_comment` child records:

```sql
INSERT INTO post_comment (post_id, review, id)
VALUES (1, 'Excellent book to understand Java Persistence', 1)
  
INSERT INTO post_comment (post_id, review, id)
VALUES (2, 'Must-read for Java developers', 2)
  
INSERT INTO post_comment (post_id, review, id)
VALUES (3, 'Five Stars', 3)
  
INSERT INTO post_comment (post_id, review, id)
VALUES (4, 'A great reference book', 4)
```

### Plain SQL

As already explained, the N+1 query problem can be triggered using any data access technology, even with plain SQL.

If you select the `post_comments` using this SQL query:

```java
List<Tuple> comments = entityManager.createNativeQuery("""
    SELECT
        pc.id AS id,
        pc.review AS review,
        pc.post_id AS postId
    FROM post_comment pc
    """, Tuple.class)
.getResultList();
```

And, later, you decide to fetch the associated `post` title for each `post_comment`:

```java
for (Tuple comment : comments) {
    String review = (String) comment.get("review");
    Long postId = ((Number) comment.get("postId")).longValue();
 
    String postTitle = (String) entityManager.createNativeQuery("""
        SELECT
            p.title
        FROM post p
        WHERE p.id = :postId
        """)
    .setParameter("postId", postId)
    .getSingleResult();
 
    LOGGER.info(
        "The Post '{}' got this review '{}'",
        postTitle,
        review
    );
}
```

You are going to trigger the N+1 query issue because, instead of one SQL query, you executed 5 (1 + 4):

```sql
SELECT
    pc.id AS id,
    pc.review AS review,
    pc.post_id AS postId
FROM post_comment pc
 
SELECT p.title FROM post p WHERE p.id = 1
-- The Post 'High-Performance Java Persistence - Part 1' got this review
-- 'Excellent book to understand Java Persistence'
    
SELECT p.title FROM post p WHERE p.id = 2
-- The Post 'High-Performance Java Persistence - Part 2' got this review
-- 'Must-read for Java developers'
     
SELECT p.title FROM post p WHERE p.id = 3
-- The Post 'High-Performance Java Persistence - Part 3' got this review
-- 'Five Stars'
     
SELECT p.title FROM post p WHERE p.id = 4
-- The Post 'High-Performance Java Persistence - Part 4' got this review
-- 'A great reference book'
```

Fixing the N+1 query issue is very easy. All you need to do is extract all the data you need in the original SQL query like this:

```java
List<Tuple> comments = entityManager.createNativeQuery("""
    SELECT
        pc.id AS id,
        pc.review AS review,
        p.title AS postTitle
    FROM post_comment pc
    JOIN post p ON pc.post_id = p.id
    """, Tuple.class)
.getResultList();
 
for (Tuple comment : comments) {
    String review = (String) comment.get("review");
    String postTitle = (String) comment.get("postTitle");
 
    LOGGER.info(
        "The Post '{}' got this review '{}'",
        postTitle,
        review
    );
}
```

This time, only one SQL query is executed to fetch all the data we are further interested in using.

### JPA and Hibernate

When using JPA and Hibernate, there are several ways you can trigger the N+1 query issue, so it’s very important to know how you can avoid these situations.

For the next examples, consider we are mapping the `post` and `post_comments` tables to the following entities:

![JPA and Hibernate](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/8974ef2f-e57c-4731-9f22-63edd2b5aed7)

The JPA mappings look like this:

```java
@Entity(name = "Post")
@Table(name = "post")
public class Post {
 
    @Id
    private Long id;
 
    private String title;
 
    //Getters and setters omitted for brevity
}
 
@Entity(name = "PostComment")
@Table(name = "post_comment")
public class PostComment {
 
    @Id
    private Long id;
 
    @ManyToOne
    private Post post;
 
    private String review;
 
    //Getters and setters omitted for brevity
}
```

#### FetchType.EAGER

Using `FetchType.EAGER` either implicitly or explicitly for your JPA associations is a bad idea because you are going to fetch way more data that you need. More, the `FetchType.EAGER` strategy is also prone to N+1 query issues.

Unfortunately, the `@ManyToOne` and `@OneToOne` associations use `FetchType.EAGER` by default, so if your mappings look like this:

```java
@ManyToOne
private Post post;
```

You are using the `FetchType.EAGER` strategy, and every time you forget to use `JOIN FETCH` when loading some `PostComment` entities with a JPQL or Criteria API query:

```java
List<PostComment> comments = entityManager
.createQuery("""
    select pc
    from PostComment pc
    """, PostComment.class)
.getResultList();
```

You are going to trigger the N+1 query issue:

```sql
SELECT
    pc.id AS id1_1_,
    pc.post_id AS post_id3_1_,
    pc.review AS review2_1_
FROM
    post_comment pc
 
SELECT p.id AS id1_0_0_, p.title AS title2_0_0_ FROM post p WHERE p.id = 1
SELECT p.id AS id1_0_0_, p.title AS title2_0_0_ FROM post p WHERE p.id = 2
SELECT p.id AS id1_0_0_, p.title AS title2_0_0_ FROM post p WHERE p.id = 3
SELECT p.id AS id1_0_0_, p.title AS title2_0_0_ FROM post p WHERE p.id = 4
```

Notice the additional SELECT statements that are executed because the `post` association has to be fetched prior to returning the `List` of `PostComment` entities.

Unlike the default fetch plan, which you are using when calling the `find` method of the `EntityManager`, a JPQL or Criteria API query defines an explicit plan that Hibernate cannot change by injecting a JOIN FETCH automatically. So, you need to do it manually.

If you didn’t need the `post` association at all, you are out of luck when using `FetchType.EAGER` because there is no way to avoid fetching it. That’s why it’s better to use `FetchType.LAZY` by default.

But, if you want to use `post` association, then you can use `JOIN FETCH` to avoid the N+1 query problem:

```java
List<PostComment> comments = entityManager.createQuery("""
    select pc
    from PostComment pc
    join fetch pc.post p
    """, PostComment.class)
.getResultList();
 
for(PostComment comment : comments) {
    LOGGER.info(
        "The Post '{}' got this review '{}'",
        comment.getPost().getTitle(),
        comment.getReview()
    );
}
```

This time, Hibernate will execute a single SQL statement:

```sql
SELECT
    pc.id as id1_1_0_,
    pc.post_id as post_id3_1_0_,
    pc.review as review2_1_0_,
    p.id as id1_0_1_,
    p.title as title2_0_1_
FROM
    post_comment pc
INNER JOIN
    post p ON pc.post_id = p.id
     
-- The Post 'High-Performance Java Persistence - Part 1' got this review
-- 'Excellent book to understand Java Persistence'
 
-- The Post 'High-Performance Java Persistence - Part 2' got this review
-- 'Must-read for Java developers'
 
-- The Post 'High-Performance Java Persistence - Part 3' got this review
-- 'Five Stars'
 
-- The Post 'High-Performance Java Persistence - Part 4' got this review
-- 'A great reference book'
```

##### Fetching Strategies

Hibernate defines four association retrieving strategies:

| Fetching Strategy | Description                                                                                                                                                                                                             |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Join              | The association is OUTER JOINED in the original SELECT statement.                                                                                                                                                       |
| Select            | An additional SELECT statement is used to retrieve the associated entity (entities).                                                                                                                                    |
| Subselect         | An additional SELECT statement is used to retrieve the whole associated collection. This mode is meant for to-many associations.                                                                                        |
| Batch             | An additional number of SELECT statements is used to retrieve the whole associated collection. Each additional SELECT will retrieve a fixed number of associated entities. This mode is meant for to-many associations. |

These fetching strategies might be applied in the following scenarios:

* The association is always initialized along with its owner (e.g. EAGER FetchType).
* The uninitialized association (e.g. LAZY FetchType) is navigated, therefore the association must be retrieved with a secondary SELECT.

The Hibernate mappings fetching information forms the global fetch plan. At query time, we may override the global fetch plan, but `only for LAZY associations`. For this we can use the fetch HQL/JPQL/Criteria directive. EAGER associations cannot be overridden, therefore tying your application to the global fetch plan.

Hibernate 3 acknowledged that LAZY should be the default association fetching strategy:

This decision was taken after noticing many performance issues associated with Hibernate 2 default eager fetching. Unfortunately, JPA has taken a different approach and decided that to-many associations be LAZY while to-one relationships are fetched eagerly.

| Association Type | Default Fetching Policy |
|------------------|-------------------------|
| @OneToMany       | LAZY                    |
| @ManyToMany      | LAZY                    |
| @ManyToOne       | EAGER                   |
| @OneToOne        | EAGER                   |

##### Eager Fetching Inconsistencies

While it may be convenient to just mark associations as EAGER, delegating the fetching responsibility to Hibernate, it’s advisable to resort to query-based fetch plans.

An EAGER association will always be fetched and the fetching strategy is not consistent across all querying techniques.

Next, I’m going to demonstrate how EAGER fetching behaves for all Hibernate querying variants.

![image](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/4ba7b8e5-64eb-4b72-83d6-2fce3a9b06ba)

The Product entity has the following associations:

```java
@ManyToOne(fetch = FetchType.EAGER)
@JoinColumn(
    name = "company_id",
    nullable = false
)
private Company company;
 
@OneToOne(
    mappedBy = "product",
    fetch = FetchType.LAZY,
    cascade = CascadeType.ALL,
    optional = false
)
private WarehouseProductInfo warehouseProductInfo;
 
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "importer_id")
private Importer importer;
 
@OneToMany(
    mappedBy = "product",
    fetch = FetchType.LAZY,
    cascade = CascadeType.ALL,
    orphanRemoval = true
)
@OrderBy("index")
private Set<Image> images = new LinkedHashSet<>();
```

The company association is marked as EAGER and Hibernate will always employ a fetching strategy to initialize it along with its owner entity.

##### Persistence Context Loading

First we’ll load the entity using the Persistence Context API:

```java
Product product = entityManager.find(Product.class, productId);
```

Which generates the following SQL SELECT statement:

```sql
Query:{[
select
    product0_.id as id1_18_1_,
    product0_.code as code2_18_1_,
    product0_.company_id as company_6_18_1_,
    product0_.importer_id as importer7_18_1_,
    product0_.name as name3_18_1_,
    product0_.quantity as quantity4_18_1_,
    product0_.version as version5_18_1_,
    company1_.id as id1_6_0_,
    company1_.name as name2_6_0_
from Product product0_
inner join Company company1_ on product0_.company_id=company1_.id
where product0_.id=?][1]
```

The EAGER company association was retrieved using an inner join. For M such associations the owner entity table is going to be joined M times.

Each extra join adds up to the overall query complexity and execution time. If we don’t even use all these associations, for every possible business scenario, then we’ve just paid the extra performance penalty for nothing in return.

##### JPQL and Criteria

```java
Product product = entityManager.createQuery(
    "select p " +
    "from Product p " +
    "where p.id = :productId", Product.class)
.setParameter("productId", productId)
.getSingleResult();
```

or with

```java
CriteriaBuilder cb = entityManager.getCriteriaBuilder();
CriteriaQuery<Product> cq = cb.createQuery(Product.class);
Root<Product> productRoot = cq.from(Product.class);
cq.where(cb.equal(productRoot.get("id"), productId));
Product product = entityManager.createQuery(cq).getSingleResult();
```

Generates the following SQL SELECT statements:

```sql
Query:{[
select
    product0_.id as id1_18_,
    product0_.code as code2_18_,
    product0_.company_id as company_6_18_,
    product0_.importer_id as importer7_18_,
    product0_.name as name3_18_,
    product0_.quantity as quantity4_18_,
    product0_.version as version5_18_
from Product product0_
where product0_.id=?][1]}
 
Query:{[
select
    company0_.id as id1_6_0_,
    company0_.name as name2_6_0_
from Company company0_
where company0_.id=?][1]}
```

Both JPQL and Criteria queries default to select fetching, therefore issuing a secondary select for each individual EAGER association. The larger the associations’ number, the more additional individual SELECTS, the more it will affect our application performance.

##### Hibernate Criteria API

While JPA 2.0 added support for Criteria queries, Hibernate has long been offering a specific [dynamic query implementation.

If the EntityManager implementation delegates method calls the legacy Session API, the JPA Criteria implementation was written from scratch. That’s the reason why Hibernate and JPA Criteria API behave differently for similar querying scenarios.

The previous example Hibernate Criteria equivalent looks like this:

```java
Product product = (Product) session
    .createCriteria(Product.class)
    .add(Restrictions.eq("id", productId))
    .uniqueResult();
```

And the associated SQL SELECT is:

```sql
Query:{[
select
    this_.id as id1_3_1_,
    this_.code as code2_3_1_,
    this_.company_id as company_6_3_1_,
    this_.importer_id as importer7_3_1_,
    this_.name as name3_3_1_,
    this_.quantity as quantity4_3_1_,
    this_.version as version5_3_1_,
    hibernatea2_.id as id1_0_0_,
    hibernatea2_.name as name2_0_0_
from Product this_
inner join Company hibernatea2_ on this_.company_id=hibernatea2_.id
where this_.id=?][1]}
```

This query uses the join fetch strategy as opposed to select fetching, employed by JPQL/HQL and Criteria API.

##### Hibernate Criteria and Eager Collections

Let’s see what happens when the image collection fetching strategy is set to EAGER:

```java
@OneToMany(
    mappedBy = "product",
    fetch = FetchType.EAGER,
    cascade = CascadeType.ALL,
    orphanRemoval = true
)
@OrderBy("index")
private Set<Image> images = new LinkedHashSet<>();
```

The following SQL is going to be generated:

```sql
Query:{[
select
    this_.id as id1_3_2_,
    this_.code as code2_3_2_,
    this_.company_id as company_6_3_2_,
    this_.importer_id as importer7_3_2_,
    this_.name as name3_3_2_,
    this_.quantity as quantity4_3_2_,
    this_.version as version5_3_2_,
    hibernatea2_.id as id1_0_0_,
    hibernatea2_.name as name2_0_0_,
    images3_.product_id as product_4_3_4_,
    images3_.id as id1_1_4_,
    images3_.id as id1_1_1_,
    images3_.index as index2_1_1_,
    images3_.name as name3_1_1_,
    images3_.product_id as product_4_1_1_
from Product this_
inner join Company hibernatea2_ on this_.company_id=hibernatea2_.id
left outer join Image images3_ on this_.id=images3_.product_id
where this_.id=?
order by images3_.index][1]}
```

Hibernate Criteria doesn’t automatically group the parent entities list. Because of the one-to-many children table JOIN, for each child entity we are going to get a new parent entity object reference (all pointing to the same object in our current Persistence Context):

```java
product.setName("TV");
product.setCompany(company);
 
Image frontImage = new Image();
frontImage.setName("front image");
frontImage.setIndex(0);
 
Image sideImage = new Image();
sideImage.setName("side image");
sideImage.setIndex(1);
 
product.addImage(frontImage);
product.addImage(sideImage);
 
List products = session
    .createCriteria(Product.class)
    .add(Restrictions.eq("id", productId))
    .list();
     
assertEquals(2, products.size());
assertSame(products.get(0), products.get(1));
```

Because we have two image entities, we will get two Product entity references, both pointing to the same first-level cache entry.

To fix it we need to instruct Hibernate Criteria to use distinct root entities:

```java
List products = session
    .createCriteria(Product.class)
    .add(Restrictions.eq("id", productId))
    .setResultTransformer(
        CriteriaSpecification.DISTINCT_ROOT_ENTITY
    )
    .list();
 
assertEquals(1, products.size());
```

The EAGER fetching strategy is a code smell. Most often it’s used for simplicity sake without considering the long-term performance penalties. The fetching strategy should never be the entity mapping responsibility. Each business use case has different entity load requirements and therefore the fetching strategy should be delegated to each individual query.

The global fetch plan should only define LAZY associations, which are fetched on a per-query basis. Combined with the [always check generated queries strategy](https://vladmihalcea.com/hibernate-facts-always-check-criteria-api-sql-queries/), the query-based fetch plans can improve application performance and reduce maintaining costs.

#### FetchType.LAZY

Even if you switch to using `FetchType.LAZY` explicitly for all associations, you can still bump into the N+1 issue.

This time, the `post` association is mapped like this:

```java
@ManyToOne(fetch = FetchType.LAZY)
private Post post;
```

Now, when you fetch the `PostComment` entities:

```java
List<PostComment> comments = entityManager
.createQuery("""
    select pc
    from PostComment pc
    """, PostComment.class)
.getResultList();
```

Hibernate will execute a single SQL statement:

```sql
SELECT
    pc.id AS id1_1_,
    pc.post_id AS post_id3_1_,
    pc.review AS review2_1_
FROM
    post_comment pc
```

But, if afterward, you are going to reference the lazy-loaded `post` association:

```java
for(PostComment comment : comments) {
    LOGGER.info(
        "The Post '{}' got this review '{}'",
        comment.getPost().getTitle(),
        comment.getReview()
    );
}
```

You will get the N+1 query issue:

```sql
SELECT p.id AS id1_0_0_, p.title AS title2_0_0_ FROM post p WHERE p.id = 1
-- The Post 'High-Performance Java Persistence - Part 1' got this review
-- 'Excellent book to understand Java Persistence'
 
SELECT p.id AS id1_0_0_, p.title AS title2_0_0_ FROM post p WHERE p.id = 2
-- The Post 'High-Performance Java Persistence - Part 2' got this review
-- 'Must-read for Java developers'
 
SELECT p.id AS id1_0_0_, p.title AS title2_0_0_ FROM post p WHERE p.id = 3
-- The Post 'High-Performance Java Persistence - Part 3' got this review
-- 'Five Stars'
 
SELECT p.id AS id1_0_0_, p.title AS title2_0_0_ FROM post p WHERE p.id = 4
-- The Post 'High-Performance Java Persistence - Part 4' got this review
-- 'A great reference book'
```

Because the `post` association is fetched lazily, a secondary SQL statement will be executed when accessing the lazy association in order to build the log message.

Again, the fix consists in adding a `JOIN FETCH` clause to the JPQL query:

```java
List<PostComment> comments = entityManager.createQuery("""
    select pc
    from PostComment pc
    join fetch pc.post p
    """, PostComment.class)
.getResultList();
 
for(PostComment comment : comments) {
    LOGGER.info(
        "The Post '{}' got this review '{}'",
        comment.getPost().getTitle(),
        comment.getReview()
    );
}
```

And, just like in the `FetchType.EAGER` example, this JPQL query will generate a single SQL statement.

#### The Best Way to Map a @Onetoone Relationship

For the following examples, I’m going to use the following `Post` and `PostDetails` classes:

![Domain Model](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/a5f9c597-5c26-4bb0-b717-8744bb9fa73d)

The `Post` entity is the parent, while the `PostDetails` is the child association because the Foreign Key is located in the `post_details` database table.

##### Typical Mapping

Most often, this relationship is mapped as follows:

```java
@Entity(name = "PostDetails")
@Table(name = "post_details")
public class PostDetails {
 
    @Id
    @GeneratedValue
    private Long id;
 
    @Column(name = "created_on")
    private Date createdOn;
 
    @Column(name = "created_by")
    private String createdBy;
 
    @OneToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "post_id")
    private Post post;
 
    public PostDetails() {}
 
    public PostDetails(String createdBy) {
        createdOn = new Date();
        this.createdBy = createdBy;
    }
 
    //Getters and setters omitted for brevity
}
```

More, even the `Post` entity can have a `PostDetails` mapping as well:

```java
@Entity(name = "Post")
@Table(name = "post")
public class Post {
 
    @Id
    @GeneratedValue
    private Long id;
 
    private String title;
 
    @OneToOne(mappedBy = "post", cascade = CascadeType.ALL,
              fetch = FetchType.LAZY, optional = false)
    private PostDetails details;
 
    //Getters and setters omitted for brevity
 
    public void setDetails(PostDetails details) {
        if (details == null) {
            if (this.details != null) {
                this.details.setPost(null);
            }
        }
        else {
            details.setPost(this);
        }
        this.details = details;
    }
}
```

However, this mapping is not the most efficient, as further demonstrated.

The `post_details` table contains a Primary Key (PK) column (e.g. `id`) and a Foreign Key (FK) column (e.g. `post_id`).

![Typical Mapping 1](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/2e8abb41-4ebc-43f9-89ce-68d3adcfe5eb)

However, there can be only one `post_details` row associated with a `post`, so it makes more sense to have the `post_details` PK mirroring the post PK.

![Typical Mapping 2](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/5f6e2a40-c5ab-4af3-b56c-17e176a34833)

This way, the `post_details` Primary Key is also a Foreign Key, and the two tables are sharing their PKs as well.

While the unidirectional `@OneToOne` association can be fetched lazily, the parent-side of a bidirectional `@OneToOne` association is not. Even when specifying that the association is not `optional` and we have the `FetchType.LAZY`, the parent-side association behaves like a `FetchType.EAGER` relationship. And [EAGER fetching is bad]().

This can be easily demonstrated by simply fetching the `Post` entity:

```java
Post post = entityManager.find(Post.class, 1L);
```

Hibernate fetches the child entity as well, so, instead of only one query, Hibernate requires two select statements:

```sql
SELECT p.id AS id1_0_0_, p.title AS title2_0_0_
FROM   post p
WHERE  p.id = 1
 
SELECT pd.post_id AS post_id3_1_0_, pd.created_by AS created_1_1_0_,
       pd.created_on AS created_2_1_0_
FROM   post_details pd
WHERE  pd.post_id = 1
```

Even if the FK is `NOT NULL` and the parent-side is aware about its non-nullability through the `optional` attribute (e.g. `@OneToOne(mappedBy = "post", fetch = FetchType.LAZY, optional = false)`), Hibernate still generates a secondary select statement.

For every managed entity, the Persistence Context requires both the entity type and the identifier, so the child identifier must be known when loading the parent entity, and the only way to find the associated `post_details` primary key is to execute a secondary query.

##### The Most Efficient Mapping

The best way to map a `@OneToOne` relationship is to use `@MapsId`. This way, you don’t even need a bidirectional association since you can always fetch the `PostDetails` entity by using the `Post` entity identifier.

The mapping looks like this:

```java
@Entity(name = "PostDetails")
@Table(name = "post_details")
public class PostDetails {
 
    @Id
    private Long id;
 
    @Column(name = "created_on")
    private Date createdOn;
 
    @Column(name = "created_by")
    private String createdBy;
 
    @OneToOne(fetch = FetchType.LAZY)
    @MapsId
    private Post post;
 
    public PostDetails() {}
 
    public PostDetails(String createdBy) {
        createdOn = new Date();
        this.createdBy = createdBy;
    }
 
    //Getters and setters omitted for brevity
}
```

This way, the `id` property serves as both Primary Key and Foreign Key. You’ll notice that the `@Id` column no longer uses a `@GeneratedValue` annotation since the identifier is populated with the identifier of the `post` association.

The `PostDetails` entity can be persisted as follows:

```java
doInJPA(entityManager -> {
    Post post = entityManager.find(Post.class, 1L);
    PostDetails details = new PostDetails("John Doe");
    details.setPost(post);
    entityManager.persist(details);
});
```

And we can even fetch the `PostDetails` using the `Post` entity identifier, so there is no need for a bidirectional association:

```java
PostDetails details = entityManager.find(
    PostDetails.class,
    post.getId()
);
```

#### Second-Level Cache

The N+1 query issue can also be triggered when using the second-level cache for fetching collections or query results.

For instance, if you execute the following JPQL query that uses the Query Cache:

```java
List<PostComment> comments = entityManager.createQuery("""
    select pc
    from PostComment pc
    order by pc.post.id desc
    """, PostComment.class)
.setMaxResults(10)
.setHint(QueryHints.HINT_CACHEABLE, true)
.getResultList();
```

If the `PostComment` is not stored in the second-level cache, N queries will be executed to fetch each individual `PostComment` association:

```sql
-- Checking cached query results in region: org.hibernate.cache.internal.StandardQueryCache
-- Checking query spaces are up-to-date: [post_comment]
-- [post_comment] last update timestamp: 6244574473195524, result set timestamp: 6244574473207808
-- Returning cached query results
  
SELECT pc.id AS id1_1_0_,
       pc.post_id AS post_id3_1_0_,
       pc.review AS review2_1_0_
FROM post_comment pc
WHERE pc.id = 3
  
SELECT pc.id AS id1_1_0_,
       pc.post_id AS post_id3_1_0_,
       pc.review AS review2_1_0_
FROM post_comment pc
WHERE pc.id = 2
  
SELECT pc.id AS id1_1_0_,
       pc.post_id AS post_id3_1_0_,
       pc.review AS review2_1_0_
FROM post_comment pc
WHERE pc.id = 1
```

The Query Cache only stored the entity identifiers of the matching `PostComment` entities. So, if the `PostComment` entities are not cached as well, they will be fetched from the database. Hence, you will get N additional SQL statements.

##### Avoiding the Issue

To avoid this issue, you have to make sure that the cached entity is stored in the second-level cache.

* Make sure that the `PostComment` entity is cacheable, meaning that you have annotated it with the Hibernate-specific `@Cache` annotation. Although JPA defines the @Cacheable annotation, that’s not enough since Hibernate needs to know what `CacheConcurrencycStrategy` you want to use for the entity in question.
* Also, make sure that the Ehcache timeToIdleSeconds or the equivalent TTL(Time to live) setting of the other second-level cache providers is greater for entities than for the Query Cache. This will ensure that entities will stay in the cache longer than the query cache result set, which only stores the entity identifiers.

## Slow Query Log

Let’s consider we have the following `Post` entity class in our application:

![Domain Model](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/4ccc3cac-1977-4af7-9dfb-33ee33306cad)

In order to activate the slow query log, you need to set the `hibernate.session.events.log.LOG_QUERIES_SLOWER_THAN_MS` property to a value that’s greater than 0, representing the query execution threshold.

In our case, any query that takes more than `25` milliseconds will trigger the slow query log entry.

If you’re using Spring Boot, you can set this Hibernate setting in the `application.properties` configuration file:

```	
spring.jpa.properties.hibernate.session.events.log.LOG_QUERIES_SLOWER_THAN_MS=25
```

And, Hibernate will log all SQL queries that took more than 25 milliseconds to be executed. In order to see the slow query log entry, you need to make sure you have the following logger name set to at least the `info` level:

```xml
<logger name="org.hibernate.SQL_SLOW" level="info"/>
```

To see how the Hibernate slow query log works, we can check the Hibernate `org.hibernate.engine.jdbc.internal.ResultSetReturnImpl` class which is used for all SQL query executions:

```java
@Override
public ResultSet extract(
        Statement statement, String sql) {
         
    sqlStatementLogger.logStatement(sql);
     
    long executeStartNanos = 0;
    if ( this.sqlStatementLogger.getLogSlowQuery() > 0 ) {
        executeStartNanos = System.nanoTime();
    }
     
    try {
        final ResultSet rs;
        try {
            jdbcExecuteStatementStart();
            rs = statement.executeQuery(sql);
        }
        finally {
            jdbcExecuteStatementEnd();
            sqlStatementLogger.logSlowQuery(
                sql,
                executeStartNanos
            );
        }
        postExtract(rs, statement);
        return rs;
    }
    catch (SQLException e) {
        throw sqlExceptionHelper.convert(
            e,
            "could not extract ResultSet"
        );
    }
}
```

So, the slow query log validates the underlying SQL query execution without taking into account how the `ResultSet` is transformed into entities, DTOs, `Tuple` instances, or the default `Object[]` array.

Next, we are going to check how the SQl query logs work for both entity queries and native SQL statements.

### Jpql Queries

When executing the following JPQL query:

```java
List<Post> posts = entityManager
.createQuery("""
    select p
    from Post p
    where lower(title) like :titlePattern
    order by p.createdOn desc
""", Post.class)
.setParameter(
    "titlePattern",
    "%Java%book%review%".toLowerCase()
)
.setFirstResult(1000)
.setMaxResults(100)
.getResultList();
```

Hibernate generates the following slow query log entry:

```
o.h.SQL_SLOW -
    SlowQuery: 32 milliseconds.
    SQL:
    'PgPreparedStatement [
        select
            p.id as id1_0_,
            p.created_by as created_2_0_,
            p.created_on as created_3_0_,
            p.title as title4_0_
        from
            post p
        where lower(p.title) like '%java%book%review%'
        order by p.created_on desc
        limit 100
        offset 1000
    ]'
```

So, it works!

The slow query threshold was set to 25 milliseconds, and, since the above SQL query took more than that, Hibernate added a slow query log entry.

### Criteria API Queries

When executing this Criteria API query:

```java
CriteriaBuilder builder = entityManager
    .getCriteriaBuilder();
 
CriteriaQuery<Post> postQuery = builder
    .createQuery(Post.class);
     
Root<Post> post = postQuery.from(Post.class);
 
postQuery
    .where(
        builder.like(
            builder.lower(post.get("title")),
            "%Java%book%review%".toLowerCase()
        )
    )
    .orderBy(
        builder.desc(post.get("createdOn"))
    );
 
List<Post> posts = entityManager.createQuery(
    postQuery
)
.setFirstResult(1000)
.setMaxResults(100)
.getResultList();
```

Hibernate generates a slow query log entry, like this one:

```
o.h.SQL_SLOW -
    SlowQuery: 27 milliseconds.
    SQL: 'PgPreparedStatement [
        select
            p.id as id1_0_,
            p.created_by as created_2_0_,
            p.created_on as created_3_0_,
            p.title as title4_0_
        from
            post p
        where
            lower(p.title) like '%java%book%review%'
        order by p.created_on desc
        limit 100
        offset 1000
    ]'
```

### Native SQL Queries

When executing the native SQL query equivalent to the previous JPQL and Criteria API queries:

```java
List<Post> posts = entityManager
.createNativeQuery("""
    SELECT p.*
    FROM post p
    WHERE LOWER(p.title) LIKE :titlePattern
    ORDER BY p.created_on DESC
""", Post.class)
.setParameter(
    "titlePattern",
    "%Java%book%review%".toLowerCase()
)
.setFirstResult(1000)
.setMaxResults(100)
.getResultList();
```

We get a slow query log message written by Hibernate:

```
o.h.SQL_SLOW -
    SlowQuery: 27 milliseconds.
    SQL: 'PgPreparedStatement [
        SELECT
            p.*
        FROM post
            p
        WHERE
            LOWER(p.title) LIKE '%java%book%review%'
        ORDER BY p.created_on DESC
        LIMIT 100
        OFFSET 1000
    ]'
```

In our case, the application query type doesn’t influence the slow query log since both JPQL and Criteria API generate SQL queries that are similar to the native SQL one we used in the last test case.

## Constraints

To maintain data integrity and consistency, or to implement business requirements, the SQL standard defines integrity constraints.

* NOT NULL: Make sure the field does not have a null value. For example, in the student information table, the student's name, date of birth, gender, etc. must have data.
* UNIQUE: Ensures that the values ​​in the field are not duplicated. For example, each student's ID card, mobile phone number, etc. need to be unique.
* Primary Key: uniquely identifies each row of data in the table. For example, in the student information table, the student number is usually used as the primary key. The primary key field cannot be empty and is unique. Each table can have one and only one primary key.
* Foreign Key: Establish referential integrity between two tables. For example, a student belongs to a class, and the class field in the student information table is a foreign key that references the primary key of the class table. For foreign key references, the data being referenced must exist; a student cannot belong to a class that does not exist.
* CHECK: Define more business rules. For example, the value of gender can only be "male" or "female", user name must be capitalized, etc.
* DEFAULT: Provide default data for the field. For example, a player's level when they sign up defaults to level one.

## Database Normalization

* Normalization is the process of organizing the data in the database.
* Normalization is used to minimize the redundancy from a relation or set of relations. It is also used to eliminate undesirable characteristics like Insertion, Update, and Deletion Anomalies.
* Normalization divides the larger table into smaller and links them using relationships.
* The normal form is used to reduce redundancy from the database table.

![Database Normalization](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/b751112f-5adb-4eb6-a29e-7b9533f358e4)

### First Normal Form (1NF)

* Data is stored in tables with rows that can be uniquely identified by a Primary Key.
* Data within each table is stored in individual columns in its most reduced form.
* There are no repeating groups.

### Second Normal Form (2NF)

* All the rules from 1NF must be satisfied.
* Only those data that relates to a table’s primary key is stored in each table.

### Third Normal Form (3NF)

* All the rules from 2NF must be satisfied.
* There should be no intra-table dependencies between the columns in each table.

### Advantages

* Normalization helps to minimize data redundancy.
* Greater overall database organization.
* Data consistency within the database.
* Much more flexible database design.
* Enforces the concept of relational integrity.

### Disadvantages

* You cannot start building the database before knowing what the user needs.
* The performance degrades when normalizing the relations to higher normal forms.
* It is very time-consuming and difficult to normalize relations of a higher degree.
* Careless decomposition may lead to a bad database design, leading to serious problems.