# React MAP 내부에서 조건문 사용하가
```js
{category.map(({ id, name }, idx) => {
        if (id === userCurrentPos || id === sendedId)
          return (
            <Link to={`/category/${id}`} className="nav-links" key={idx}>
              <li className="curCategory">{name}</li>
            </Link>
          );
        else
          return (
            <Link to={`/category/${id}`} className="nav-links" key={idx}>
              <li>{name}</li>
            </Link>
          );
      })}
```