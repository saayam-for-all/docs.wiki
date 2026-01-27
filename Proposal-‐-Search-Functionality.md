<h1>Functional Specification</h1>
<h2>Universal Search Functionality – Dashboard</h2>
<h3>Document Version</h3>
<ul>
    <li><strong>Version:</strong> 1.0</li>
    <li><strong>Author:</strong> Varshini</li>
    <li><strong>Stakeholders:</strong> Product, Engineering (Backend, Frontend, Data/Geospatial), QA, UX</li>
    <li><strong>Status:</strong> Proposal / Initial Specification</li>
</ul>
<hr>
<h2>1. Purpose</h2>
<p> The purpose of this document is to define the functional requirements for a <strong>universal search capability</strong> within the application dashboard. The search feature will enable logged-in users to enter a <strong>single free-text query</strong>    and quickly find or navigate to relevant entities across the application. </p>
<p> The initial implementation will focus on a <strong>simple, fast, and cost-effective</strong> keyword-based search aligned with the 1.0 MVP scope, while being architected to support future enhancements such as intent-aware and intelligent search. </p>
<hr>
<h2>2. Scope</h2>
<h3>In Scope (Phase 1 / MVP)</h3>
<ul>
    <li>Universal search bar available on the application dashboard</li>
    <li>Single free-text input without requiring users to select entity types</li>
    <li>Keyword-based interpretation of user input</li>
    <li>Search across multiple internal entity types</li>
    <li>Ranked search results based on relevance</li>
    <li>Role-based access control applied to search results</li>
    <li>Direct navigation to relevant detail or context pages</li>
    <li>Automatic navigation when only one confident match is found</li>
</ul>
<h3>Out of Scope (Phase 1)</h3>
<ul>
    <li>Advanced autocomplete or predictive suggestions</li>
    <li>Natural language question answering</li>
    <li>Semantic or vector-based search</li>
    <li>Personalized or recommendation-based ranking</li>
    <li>External data or internet search</li>
    <li>Voice-based search</li>
</ul>
<hr>
<h2>3. User Roles</h2>
<p>The system supports the following user roles:</p>
<ul>
    <li>Beneficiary</li>
    <li>Volunteer</li>
    <li>Organization</li>
    <li>Donor</li>
    <li>Admin</li>
    <li>Super Admin</li>
</ul>
<p> Search results and accessible entities must be <strong>filtered based on the user’s role and permissions</strong>. Users must only see entities they are authorized to access. </p>
<hr>
<h2>4. User Experience Overview</h2>
<h3>4.1 Entry Point</h3>
<ul>
    <li>A single search input field displayed prominently in the dashboard header</li>
    <li>The search field is visible only to authenticated users</li>
</ul>
<h3>4.2 User Input Characteristics</h3>
<p>The search field must accept:</p>
<ul>
    <li>Numeric input (e.g., IDs)</li>
    <li>Text input (partial or full)</li>
    <li>Mixed alphanumeric input</li>
</ul>
<p>Example inputs:</p>
<ul>
    <li><code>0005</code></li>
    <li><code>Varshini</code></li>
    <li><code>dry cleaning</code></li>
    <li><code>social connection</code></li>
</ul>
<hr>
<h2>5. Searchable Entities</h2>
<p>The search functionality must support the following internal entity types in Phase 1:</p>
<table>
    <tr>
        <th>Entity Type</th>
        <th>Examples</th>
    </tr>
    <tr>
        <td>Help Requests</td>
        <td>Request ID, title, description, category</td>
    </tr>
    <tr>
        <td>Users</td>
        <td>User ID, name, username</td>
    </tr>
    <tr>
        <td>Organizations</td>
        <td>Organization name</td>
    </tr>
    <tr>
        <td>Categories / Tags</td>
        <td>Help categories, labels</td>
    </tr>
    <tr>
        <td>Companies</td>
        <td>Company names (if applicable)</td>
    </tr>
</table>
<p> If only one confident match exists, the system should <strong>navigate directly</strong> to the relevant page without showing intermediate results. </p>
<hr>
<h2>6. Search Behavior & Ranking</h2>
<ul>
    <li>Results must be ranked based on keyword relevance</li>
    <li>Title and identifier matches should be weighted higher than description matches</li>
    <li>Results across different entity types should be presented in a unified ranked list</li>
    <li>Result count should be limited to ensure fast response times</li>
</ul>
<hr>
<h2>7. Navigation & Context</h2>
<ul>
    <li>Each search result must support direct navigation to the relevant detail page</li>
    <li>Where possible, navigation should include contextual hints (e.g., anchors or highlights)</li>
    <li>The search experience should resemble familiar “search and jump” patterns seen in common applications</li>
</ul>
<hr>
<h2>8. Access Control & Security</h2>
<ul>
    <li>All search results must respect <strong>role-based permissions</strong></li>
    <li>Users must not see:
        <ul>
            <li>Entities they are not authorized to access</li>
            <li>Data belonging to restricted roles or organizations</li>
        </ul>
    </li>
    <li>Super Admins may search across all entities</li>
</ul>
<h3>8.1 Authorization-Aware Search Enforcement</h3>
<ul>
The universal search functionality must strictly enforce authorization at query time.

  <li>Search must be performed only on the subset of data the user is authorized to access</li>
  <li>The system must not search across the entire database and filter results afterward</li>
  <li>Authorization constraints must be applied before executing any search query</li>

For every search request, the backend must determine the user’s authorization context (role, organization, ownership, assignments, visibility rules) and scope the searchable dataset accordingly.
</ul>
<h3>Help Request Search Authorization</h3>
<ul>
When searching Help Requests, results must be restricted based on the user’s role and access permissions:
  <li>Beneficiaries may search only their own help requests</li>
  <li>Volunteers may search help requests assigned to them or marked as publicly visible</li>
  <li>Organizations may search help requests created by or associated with their organization</li>
  <li>Admin users may search help requests within their administrative scope</li>
  <li>Super Admin users may search all help requests</li>
At no point should a user be able to view, infer, or discover help requests they are not authorized to access.
</ul>

<h3>Security Guarantees</h3>
<ul>
The search system must ensure that:
  <li>Unauthorized entities are never included in search queries
  <li>Unauthorized entities are never returned in search results
  <li>Search responses do not leak restricted data through IDs, titles, counts, or metadata
</ul>
<hr>
<h2>9. Backend & Technical Considerations</h2>
<h3>9.1 Architecture (Phase 1)</h3>
<ul>
    <li>Search service implemented in <strong>Python (Flask)</strong></li>
    <li>Centralized search API endpoint</li>
    <li>Keyword-based query processing</li>
    <li>Retrieval from internal data sources only</li>
    <li>Database-native search capabilities preferred for performance and cost efficiency</li>
    <li>Authorization filters must be enforced at the database query level, not via post-processing in application logic<li>
</ul>
<h3>9.2 Future Enhancements (Out of Scope for Phase 1)</h3>
<ul>
    <li>Intent-aware or Gen-AI–assisted search</li>
    <li>Retrieval-Augmented Generation (RAG)</li>
    <li>Vector-based semantic search</li>
    <li>Learning from historical search behavior</li>
    <li>Autocomplete and intelligent suggestions</li>
</ul>
<hr>
<h2>10. Performance Requirements</h2>
<ul>
    <li>Search results must be returned within <strong>≤ 500 ms</strong> for standard queries</li>
    <li>The system must efficiently support partial keyword matches</li>
</ul>
<hr>
<h2>11. Error Handling</h2>
<ul>
    <li>If no results are found:
        <ul>
            <li>Display a clear “No results found” message</li>
        </ul>
    </li>
    <li>If input is invalid or too short:
        <ul>
            <li>Provide guidance or example searches</li>
        </ul>
    </li>
</ul>
<hr>
<h2>12. Success Criteria</h2>
<p>The search feature will be considered successful if:</p>
<ul>
    <li>Users can locate entities without knowing exact IDs</li>
    <li>Navigation to target pages requires <strong>a single search action</strong></li>
    <li>Search behavior feels intuitive and familiar</li>
    <li>The system scales as data volume grows</li>
</ul>
<hr>
<h2>13. Deliverables</h2>
<ul>
    <li>Functional specification (this document)</li>
    <li>High-level architecture diagram</li>
    <li>Backend API contract definitions</li>
    <li>UX wireframes</li>
</ul>