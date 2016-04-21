
### 1. 首先是module，有定义： 
```c
ngx_module_t  ngx_http_xxx_module = { ..., &ngx_http_xxx_module_ctx, ... };
ngx_http_module_t  ngx_http_xxx_module_ctx = { ..., ngx_http_xxx_init, ... };
```

### 2. handler module 本身提供的接口：
```c
static ngx_int_t ngx_http_xxx_handler(ngx_http_request_t *r);
```


### 3. ngx_http_phases:
```c
typedef enum {
    NGX_HTTP_POST_READ_PHASE = 0,

    NGX_HTTP_SERVER_REWRITE_PHASE,	// ngx_http_core_rewrite_phase, ngx_http_rewrite_module and ngx_http_rewrite_handler

    NGX_HTTP_FIND_CONFIG_PHASE,		// ngx_http_core_find_config_phase
    NGX_HTTP_REWRITE_PHASE,         // ngx_http_core_rewrite_phase, ngx_http_rewrite_module and ngx_http_rewrite_handler
    NGX_HTTP_POST_REWRITE_PHASE,	// ngx_http_core_post_rewrite_phase

    NGX_HTTP_PREACCESS_PHASE,		// (ngx_http_limit_conn_module and ngx_http_limit_conn_handler) or (ngx_http_limit_req_module and ngx_http_limit_req_handler)

    NGX_HTTP_ACCESS_PHASE,		    // ngx_http_core_access_phase, (ngx_http_access_module and ngx_http_access_handler) or (ngx_http_auth_basic_module and ngx_http_auth_basic_handler)
    NGX_HTTP_POST_ACCESS_PHASE,		// ngx_http_core_post_access_phase

    NGX_HTTP_TRY_FILES_PHASE,		// ngx_http_core_try_files_phase
    NGX_HTTP_CONTENT_PHASE,		    // ngx_http_core_content_phase, (ngx_http_static_module and ngx_http_static_handler) or (ngx_http_index_module and ngx_http_index_handler) or (ngx_http_autoindex_module and ngx_http_autoindex_handler)

    NGX_HTTP_LOG_PHASE			    // ngx_http_log_module and ngx_http_log_handler
} ngx_http_phases;


/* 注意 ngx_http_handler_pt 和 ngx_http_phase_handler_pt 的区别：前者为 handler，后者为 checker。
 * 注意 ngx_http_phase_handler_t 和 ngx_http_phase_handler_pt 的区别：前者为 struct，后者为函数指针。
 */
typedef ngx_int_t (*ngx_http_handler_pt)(ngx_http_request_t *r);

typedef struct ngx_http_phase_handler_s  ngx_http_phase_handler_t;

typedef ngx_int_t (*ngx_http_phase_handler_pt)(ngx_http_request_t *r,
    ngx_http_phase_handler_t *ph);

struct ngx_http_phase_handler_s {
    ngx_http_phase_handler_pt  checker;
    ngx_http_handler_pt        handler;
    ngx_uint_t                 next;
};


typedef struct {
    ngx_http_phase_handler_t  *handlers;
    ngx_uint_t                 server_rewrite_index;
    ngx_uint_t                 location_rewrite_index;
} ngx_http_phase_engine_t;


/* 每一个 phase 都对应有一个 ngx_http_phase_t，即表示一个 phase 可以有多个 handler。
 */
typedef struct {
    ngx_array_t                handlers; // 存储 ngx_http_phase_handler_t*
} ngx_http_phase_t;
```


### 4. http phase handler module 的 init 函数的设计：
```c
static ngx_int_t ngx_http_xxx_init(ngx_conf_t *cf)
{
    ngx_http_handler_pt        *h;
    ngx_http_core_main_conf_t  *cmcf;

    cmcf = ngx_http_conf_get_module_main_conf(cf, ngx_http_core_module);

    h = ngx_array_push(&cmcf->phases[NGX_HTTP_XXX_PHASE].handlers);  // 将 phase 与 handler 绑定，ngx_http_phase_t phases[NGX_HTTP_LOG_PHASE + 1];
    if (h == NULL) {
        return NGX_ERROR;
    }

    *h = ngx_http_xxx_handler;

    return NGX_OK;
}
```

### 5. 对应的 checker 接口：
```c
ngx_int_t ngx_http_core_generic_phase(ngx_http_request_t *r, ngx_http_phase_handler_t *ph); // default phase
ngx_int_t ngx_http_core_rewrite_phase(ngx_http_request_t *r, ngx_http_phase_handler_t *ph);
ngx_int_t ngx_http_core_find_config_phase(ngx_http_request_t *r, ngx_http_phase_handler_t *ph);
ngx_int_t ngx_http_core_post_rewrite_phase(ngx_http_request_t *r, ngx_http_phase_handler_t *ph);
ngx_int_t ngx_http_core_access_phase(ngx_http_request_t *r, ngx_http_phase_handler_t *ph);
ngx_int_t ngx_http_core_post_access_phase(ngx_http_request_t *r, ngx_http_phase_handler_t *ph);
ngx_int_t ngx_http_core_try_files_phase(ngx_http_request_t *r, ngx_http_phase_handler_t *ph);
ngx_int_t ngx_http_core_content_phase(ngx_http_request_t *r, ngx_http_phase_handler_t *ph);
```

### 6. 运行所有的 phases
```c
void ngx_http_core_run_phases(ngx_http_request_t *r)
{
    ngx_int_t                   rc;
    ngx_http_phase_handler_t   *ph;
    ngx_http_core_main_conf_t  *cmcf;

    cmcf = ngx_http_get_module_main_conf(r, ngx_http_core_module);

    ph = cmcf->phase_engine.handlers;

    while (ph[r->phase_handler].checker) {

        rc = ph[r->phase_handler].checker(r, &ph[r->phase_handler]);

        if (rc == NGX_OK) {
            return;
        }
    }
}

// notes 1.
r->phase_handler, 为 ngx_int_t 型变量，值为 enum ngx_http_phases 的枚举值。

// notes 2.
checker, 即 ngx_http_core_xxxx_phase() ：
{
	      ph++; r->phase_handler++; return NGX_AGAIN;  => xxx_phase()从小到大一步一步执行。
  or 
  	      return NGX_OK;      
}

// notes 3.
&ph[r->phase_handler], 即 ngx_http_phase_handler_t *ph，为结构体指针。
 
  
```

### 7. phase check 示例：
```c
ngx_int_t ngx_http_core_content_phase(ngx_http_request_t *r,
    ngx_http_phase_handler_t *ph)
{
    size_t     root;
    ngx_int_t  rc;
    ngx_str_t  path;

    if (r->content_handler) {
        r->write_event_handler = ngx_http_request_empty_handler;
        ngx_http_finalize_request(r, r->content_handler(r));
        return NGX_OK;
    }

    ngx_log_debug1(NGX_LOG_DEBUG_HTTP, r->connection->log, 0,
                   "content phase: %ui", r->phase_handler);

    rc = ph->handler(r); // call the phase handler

    if (rc != NGX_DECLINED) {
        ngx_http_finalize_request(r, rc);
        return NGX_OK;
    }

    /* rc == NGX_DECLINED */

    ph++;

    if (ph->checker) {
        r->phase_handler++;
        return NGX_AGAIN;
    }

    /* no content handler was found */

    if (r->uri.data[r->uri.len - 1] == '/') {

        if (ngx_http_map_uri_to_path(r, &path, &root, 0) != NULL) {
            ngx_log_error(NGX_LOG_ERR, r->connection->log, 0,
                          "directory index of \"%s\" is forbidden", path.data);
        }

        ngx_http_finalize_request(r, NGX_HTTP_FORBIDDEN);
        return NGX_OK;
    }

    ngx_log_error(NGX_LOG_ERR, r->connection->log, 0, "no handler found");

    ngx_http_finalize_request(r, NGX_HTTP_NOT_FOUND);
    return NGX_OK;
}
```
