https://gamma.app/signup?r=p6e1qv05p68rlg3



https://gamma.app/workspaces/bvuuwsxryuo2gd6/join?code=es3qx76gu2a3yei


+-----------------------+
|    HTTP Request       |
+-----------------------+
            |
            v
+-----------------------+
| SecurityFilterChain   |  <- @Bean
|  (configure(HttpSecurity)) 
|  - URL rules
|  - CSRF/CORS
|  - Exception handling
+-----------------------+
            |
            v
+-----------------------+
| AuthenticationManager |  <- @Bean
|  - Manages authentication process
+-----------------------+
            |
            v
+-----------------------+
| AuthenticationProvider|  <- @Bean
|  - DaoAuthenticationProvider
|  - Uses UserDetailsService
|  - Uses PasswordEncoder
+-----------------------+
            |
            v
+-----------------------+
| CustomUserDetailsService |
|  - Loads user from DB
+-----------------------+
            |
            v
+-----------------------+
| BCryptPasswordEncoder  |  <- @Bean
|  - Encodes & matches passwords
+-----------------------+
