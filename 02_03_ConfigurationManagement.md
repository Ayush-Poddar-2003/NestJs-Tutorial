# Configuration Management?
Process of managing application settings separately from the application's source code.

Examples of application configurations:
- Database connection URL
- Server port
- API keys
- Authentication secrets
- External API URLs
- Environment-specific settings

---

## Environment variables
Key-value pairs provided to an application by its execution environment.

**Why do we need Environment Variables?**  
Imagine you have three environments:
- Local development
- Testing
- Production
Each environment might use a different database URL.

Without environment variables, you might have to modify your source code whenever you switch environments.  
With environment variables, the same application code can use different configurations depending on where it runs.