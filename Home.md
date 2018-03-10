Welcome to the CPOST-supportportal wiki!
Postgres database

`CREATE TABLE notes (`
    `popisid integer NOT NULL,`
    `vlaknoid integer,`
    `kdo character varying(40),`
    `kdy date,`
    `popis character varying(1024)`
`);`


`ALTER TABLE public.notes OWNER TO postgres;`

`--`
`-- Name: notes_popisid_seq; Type: SEQUENCE; Schema: public; Owner: postgres`
`--`

`CREATE SEQUENCE notes_popisid_seq`
    `START WITH 1`
    `INCREMENT BY 1`
    `NO MINVALUE`
    `NO MAXVALUE`
    `CACHE 1;`


`ALTER TABLE public.notes_popisid_seq OWNER TO postgres;`

`--`
`-- Name: notes_popisid_seq; Type: SEQUENCE OWNED BY; Schema: public; Owner: postgres`
`--`

`ALTER SEQUENCE notes_popisid_seq OWNED BY notes.popisid;`


`--`
`-- Name: topic; Type: TABLE; Schema: public; Owner: postgres; Tablespace:`
`--`

`CREATE TABLE topic (`
    `topicid integer,`
    `topicname character varying(80)`
`);`


`ALTER TABLE public.topic OWNER TO postgres;`

`--`
`-- Name: vlakno; Type: TABLE; Schema: public; Owner: postgres; Tablespace:`
`--`

`CREATE TABLE vlakno (`
    `vlaknoid integer NOT NULL,`
    `result boolean,`
    `topicid integer,`
    `vlaknoname character varying(80)`
`);`


`ALTER TABLE public.vlakno OWNER TO postgres;`

`--`
`-- Name: vlakno_vlaknoid_seq; Type: SEQUENCE; Schema: public; Owner: postgres`
`--`

`CREATE SEQUENCE vlakno_vlaknoid_seq`
    `START WITH 1`
    `INCREMENT BY 1`
    `NO MINVALUE`
    `NO MAXVALUE`
    `CACHE 1;`


`ALTER TABLE public.vlakno_vlaknoid_seq OWNER TO postgres;`

`--`
`-- Name: vlakno_vlaknoid_seq; Type: SEQUENCE OWNED BY; Schema: public; Owner: postgres`
`--`

`ALTER SEQUENCE vlakno_vlaknoid_seq OWNED BY vlakno.vlaknoid;`


`--`
`-- Name: popisid; Type: DEFAULT; Schema: public; Owner: postgres`
`--`

`ALTER TABLE ONLY notes ALTER COLUMN popisid SET DEFAULT nextval('notes_popisid_seq'::regclass);`



