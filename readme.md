 **SSH into your QNAP after you have installed Container Station then exec:**
 
 docker run -d \
> --name=qdirstat \
> -p 5800:5800 \
> -v /share/Container/qdirstat:/config:rw \
> -v /share/CACHEDEV1_DATA:/storage:ro \
> jlesage/qdirstat


credit to: https://www.reddit.com/r/qnap/comments/ff0813/tutorial_monitor_your_storage_space_with_qdirstat/
