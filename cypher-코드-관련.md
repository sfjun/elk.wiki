- 모두 삭제
MATCH (n) DETACH DELETE n

- 노드생성

CREATE (sally:Person {name: 'Sally', age: 32 })
CREATE (john:Person {name: 'John', age: 27 })
CREATE (gdb:Book {title: 'Graph Databases', authors: ['Ian Robin', 'xxxx'] })

- 관계생성

CREATE (sally)-[:FRIEND_OF {since:135778400}]->(john)
CREATE (sally)-[:HAS_READ {rating: 4, on: 1360396800}]->(gdb)
CREATE (john)-[:HAS_READ {rating: 5, on: 1359878400}]->(gdb)

CREATE (Sally)-[:FRIEND_OF {since:135778400}]->(john)
CREATE (Sally)-[:HAS_READ {rating: 4, on: 1360396800}]->(gdb)
CREATE (John)-[:HAS_READ {rating: 5, on: 1359878400}]->(gdb)


-질의하기
MATCH (sally:Person {name: 'Sally'})
MATCH (john:Person {name: 'John'})
MATCH (sally)-[r:FRIEND_OF]-(john)
RETURN r.since AS friends_since

MATCH (gdb:Book {title: 'Graph Databases'})
MATCH (gdb)-[r:HAS_READ]-()
RETURN avg(r.rating) AS average_rating

