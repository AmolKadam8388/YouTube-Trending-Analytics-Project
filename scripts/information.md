Bronze Bucket Name - yt-data-pipeline-bronze-ar-ap-south-1-dev
Silver Bucket Name - yt-data-pipeline-silver-ar-ap-south-1-dev 
Gold Bucket Name - yt-data-pipeline-gold-ar-ap-south-1-dev

Script Bucket Name - yt-data-pipeline-script-ar-ap-south-1-dev

SNS ARN - arn:aws:sns:ap-south-1:367553825055:yt-data-pipeline-alerts-dev:e24436a4-278c-404b-85d1-28ca48e5fb6b

Glue bronze - yt-pipeline-bronze-dev
Glue Silver - yt-pipeline-silver-dev
Glue Gold - yt-pipeline-gold-dev

Parameters for ETL JOB - yt-data-pipeline-bronze-silver-dev
--bronze_database yt-pipeline-bronze-dev
--bronze_table raw_statistics
--silver_bucket yt-data-pipeline-silver-ar-ap-south-1-dev
--silver_database yt-pipeline-silver-dev
--silver_table clean_statistics


Parameters for ETL JOB - yt-data-pipeline-silver-to-gold-dev
--silver_database yt-pipeline-silver-dev
--gold_bucket yt-data-pipeline-gold-ar-ap-south-1-dev
--gold_database yt-pipeline-gold-dev