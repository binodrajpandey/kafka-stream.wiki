1. `Stream` from kafka               <null, "Kafka Kafka Stream">
2. `MapValues` lowercase.            <null, "kafka kafka stream">
3. `FlatMapValues` split by space <null,"kafka">, <null,"kafka">, <null,"stream">
4. `SelectKey` to apply a key <"kafka", "kafka">, <"kafka", "kafka">, <"stream", "stream">
5. `GroupByKey` before aggregation (<"kafka","kafka">,<"kafka","kafka">), (<"stream">, <"stream">)
6. `Count` occurrences in each group <"kafka",2>, <"stream",1>
7. `To` write the result back to kafka. 
