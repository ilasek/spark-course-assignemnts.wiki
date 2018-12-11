Welcome to the spark-course-assignemnts wiki!

ssh -i ~/.ssh/my_key.pem hadoop@ec2-3-80-185-78.compute-1.amazonaws.com


`val categories = spark.read.json("/data/categories_single_line.json")
    .select($"id", $"kind", $"snippet.assignable", $"snippet.channelId", $"snippet.title".as("category_name"));
categories.createOrReplaceTempView("categories")`
