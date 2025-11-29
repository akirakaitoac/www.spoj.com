```cpp
#include <bits/stdc++.h>
using namespace std;

void fix_IO()
{
    ios_base::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
}

void file_STD(const string& file_Name = "")
{
    const string INP_File = file_Name + ".INP";
    const string OUT_File = file_Name + ".OUT";
    if (fopen(INP_File.c_str(), "r"))
    {
        freopen(INP_File.c_str(), "r", stdin);
        freopen(OUT_File.c_str(), "w", stdout);
    }
}

struct Edge
{
    int Node;
    long long Weight;
};

struct Node
{
    int Node;
    long long dist_Node;
};

struct cmp
{
    bool operator() (Node a, Node b)
    {
        return a.dist_Node > b.dist_Node;
    }
};

const long long INF = LLONG_MAX;
int n, m;
vector<vector<Edge>> adj;
vector<bool> visited;
vector<long long> dist;

void dijkstra(int s, int t)
{
    dist.resize(n + 1, INF);
    visited.resize(n + 1, false);
    dist[s] = 0;
    priority_queue<Node, vector<Node>, cmp> pq;
    pq.push({s, dist[s]});
    while(pq.size())
    {
        Node x = pq.top();
        pq.pop();
        int u = x.Node;
        if(visited[u])
        {
            continue;
        }
        visited[u] = true;
        for(auto e : adj[u])
        {
            int v = e.Node;
            long long w = e.Weight;
            if(dist[v] > dist[u] + w)
            {
                dist[v] = dist[u] + w;
                pq.push({v, dist[v]});
            }
        }
    }
    if (dist[t] == INF)
    {
        cout << "NO" << '\n';
    }
    else
    {
        cout << dist[t] << '\n';
    }
}

int t;

void read_Data()
{
    cin >> t;
    while (t--)
    {
        adj.clear();
        visited.clear();
        dist.clear();
        cin >> n >> m;
        adj.resize(n + 1);
        for (int i = 0; i < m; i++)
        {
            int u, v, w;
            cin >> u >> v >> w;
            adj[u].push_back({v, w});
        }
        int s, t;
        cin >> s >> t;
        dijkstra(s, t);
    }
}

int main()
{
    fix_IO();
    file_STD("EZDIJKST");
    read_Data();
    return 0;
}

/*
[Info]
Akira Kaito | Handle: akirakaitoac
Tui La No Mo Ka | Handle: tuilanomoka
[Info]
*/
```
