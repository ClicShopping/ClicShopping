/*
// Example CURL command for testing the RAG-BI API endpoint
// Note: Use a valid Base64 encoded "username:key"
//   Example: echo -n "RagBI:YOUR_KEY" | base64
curl "http://localhost/clicshopping_test/index.php?mcp&ChatRagBI&action=analyze" \
-H "Authorization: Basic Token" \
-H "Content-Type: application/json" \
-d '{"message":"liste les produits","queryType":"analytics"}'
*/

Authorized values for queryType:
query
analyze
search
report


example
curl -X POST "http://localhost/clicshopping_test/index.php?mcp&ChatRagBI&action=query"   -H "Authorization: Basic <base64 of username:mcp_key>"   -H "Content-Type: application/json"   -d '{"message":"liste les produits","queryType":"analytics"}'

To use LmStudio, use the port 41343 - localhost:41343 as server
