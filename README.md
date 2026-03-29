# Kadane-s-Algorithm-maximum-subarray-sum
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int n=nums.size();
        int max=nums[0];
        int curr=0;
        for(int i=0;i<n;i++){
            curr=curr+nums[i];
            if(curr>max){
                max=curr;
            }
            if(curr<0){
                curr=0;
            }
        }
        return max;
    }
};
