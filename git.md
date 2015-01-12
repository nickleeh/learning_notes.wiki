
# set proxy for git
    git config --global http.proxy %HTTP_PROXY%

## Set goagent as git proxy
    git config --global http.proxy 127.0.0.1:8087

This would add the following lines to `~/.gitconfig`
    
    [http]
        proxy = 127.0.0.1:8087