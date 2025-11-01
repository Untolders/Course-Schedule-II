You are given n courses, labeled from 0 to n - 1 and a 2d array prerequisites[][] where prerequisites[i] = [x, y] indicates that we need to take course  y first if we want to take course x.

Find the ordering of courses we should take to complete all the courses.

Note: There may be multiple correct orders, you just need to return any one of them. If it is impossible to finish all tasks, return an empty array. The Driver code will print true if you return any correct order of courses else it will print false. 

Examples:
```
Input: n = 3, prerequisites[][] = [[1, 0], [2, 1]]
Output: true
Explanation: To take course 1, you must finish course 0. To take course 2, you must finish course 1. So the only valid order is [0, 1, 2].
```
```
Input: n = 4, prerequisites[][] = [[2, 0], [2, 1], [3, 2]]
Output: true
Explanation: Course 2 requires both 0 and 1. Course 3 requires course 2. Hence, both [0, 1, 2, 3] and [1, 0, 2, 3] are valid.
```
Constraints:
1 ≤ n ≤ 104
0 ≤ prerequisites.size() ≤ 105
0 ≤ prerequisites[i][0], prerequisites[i][1] < n
All prerequisite pairs are unique
prerequisites[i][0] ≠ prerequisites[i][1]

```cpp
class Solution {
  public:
      virtual bool checkCycle(int i, vector<vector<int>> &adj, vector<bool> &f1, vector<bool> &f2){
      f1[i]=true;       
      f2[i]=true;
      
      for(int x: adj[i]){
          if(!f1[x]){
              if(checkCycle(x, adj, f1, f2))
                return true;
          }
          else if(f2[x])
            return true;
      }
      
      f2[i] = false;
      return false;
     
    }
    
    virtual void setIndeg(int i, vector<vector<int>> &adj, vector<int> &indeg){
      queue<pair<int, int>> q;
      q.push({i, 0});
      while(!q.empty()){
        auto z = q.front();
        q.pop();
        
        int x = z.first;
        int cost = z.second;
        
        for(int m: adj[x]){
            if(indeg[m] < (cost+1)){
                indeg[m] = cost+1;
                q.push({m, cost+1});
            }
              
        }
        
      }
      return;         
    }
  
    virtual vector<int> findOrder(int n, vector<vector<int>> &prerequisites) {
      vector<vector<int>> adj(n);
      vector<int> indeg(n, 0);
      for(auto z: prerequisites){
          adj[z[1]].push_back(z[0]);
      }
      
    //   for(int i=0;i<n;i++){
    //       cout<<i<<" - ";
    //       for(auto z: adj[i])
    //         cout<<z<<" ";
    //       cout<<endl;    
    //   }
      
      
      vector<int> ans;
      
      vector<bool> f1(n, false);
      vector<bool> f2(n, false);
      
      for(int i=0;i<n;i++){
        if(checkCycle(i, adj, f1, f2))
          return ans;
      }
      
      
      queue<int> store;
      for(int i=0;i<n;i++){
        if(indeg[i] == 0)
          store.push(i);
      }
      
      if(store.empty())
        return ans;
      
      //fixing Indeg
      while(!store.empty()){
          int i = store.front();
          store.pop();
          setIndeg(i, adj, indeg);
      }
      
      queue<int> kk;
      for(int i=0;i<n;i++){
          if(indeg[i] == 0)
            kk.push(i);
      }
      
      while(!kk.empty()){
        int i = kk.front();
        kk.pop();
        
        ans.push_back(i);
        for(int x=0;x<n;x++){
            indeg[x]--;
            if(indeg[x] == 0)
              kk.push(x);
        }
        
      }
      
      
      return ans;
    }
};
```
