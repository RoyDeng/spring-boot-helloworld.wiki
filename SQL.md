## N+1 Query

The N+1 query problem happens when the data access framework executes N additional SQL statements to fetch the same data that could have been retrieved when executing the primary SQL query.

The larger the value of N, the more queries will be executed and the larger the performance impact. And, unlike the [slow query log]() that can help you find slow-running queries, the N+1 issue won’t be spotted because each individual additional query runs sufficiently fast to not trigger the slow query log.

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