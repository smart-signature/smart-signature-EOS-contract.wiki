## Early Access

`    struct [[eosio::table("players")]] player_info`
    `{`
        `asset sign_income; // 签名收入`
        `asset share_income; // 分享收入 `
    `};    `

    `struct[[eosio::table("signs")]] sign_info : nft::st_nft`
    `{`
        `uint64_t id; // 签名 id`
        `name creator; // 创建者`
        `uint64_t fission_factor; // 裂变系数`
    `};`

    `struct [[eosio::table("shares")]] share_info`
    `{`
        `uint64_t id; // 对应的签名的 id`
        `asset sponsor; // 打赏了多少钱`
        `asset quota; // 还剩多少配额`
    `};    `