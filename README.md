<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Тортики &amp; Тістечка</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header class="header">
        <h1>Тортики <span class="amp">&amp;</span> Тістечка</h1>
    </header>
    <div class="container">
        <input type="radio" name="filter" id="filter-all" checked>
        <input type="radio" name="filter" id="filter-pie">
        <input type="radio" name="filter" id="filter-roll">
        <input type="radio" name="filter" id="filter-cheesecake">
        <input type="radio" name="filter" id="filter-pastry">
        <input type="radio" name="filter" id="filter-cake">
        <input type="radio" name="calories" id="cal-300">
        <input type="radio" name="calories" id="cal-400">
        <input type="radio" name="calories" id="cal-500">
        <input type="radio" name="calories" id="cal-600" checked>
        <aside class="sidebar">
            <div class="calories-filter">
                <p class="calories-title">Калорії у порції</p>      
                <div class="css-slider">
                    <div class="slider-line"></div>
                    <span class="thumb-fixed" title="0 кКал"></span>
                    <span class="thumb-movable"></span>
                    <label for="cal-300" class="tick tick-300" title="До 300 кКал"></label>
                    <label for="cal-400" class="tick tick-400" title="До 400 кКал"></label>
                    <label for="cal-500" class="tick tick-500" title="До 500 кКал"></label>
                    <label for="cal-600" class="tick tick-600" title="До 600 кКал"></label>
                </div>
                <p class="calories-range">
                    Від 0 до 
                    <span class="val-300">300</span>
                    <span class="val-400">400</span>
                    <span class="val-500">500</span>
                    <span class="val-600">600</span>
                    кКал
                </p>
                <div class="cal-steps-labels">
                    <label for="cal-300">300</label>
                    <label for="cal-400">400</label>
                    <label for="cal-500">500</label>
                    <label for="cal-600">600</label>
                </div>
            </div>
            <div class="filter-buttons">
                <label for="filter-pie" class="filter-btn">Пиріг</label>
                <label for="filter-roll" class="filter-btn">Рулет</label>
                <label for="filter-cheesecake" class="filter-btn">Сирники</label>
                <label for="filter-pastry" class="filter-btn">Тістечко</label>
                <label for="filter-cake" class="filter-btn">Торт</label>
                <label for="filter-all" class="filter-btn reset-btn">Скинути фільтр</label>
            </div>
        </aside>
        <main class="gallery">
            <article class="card cake cal-300">
                <div class="card-top">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=500&q=80" alt="Торт Сметанковий">
                    </div>
                    <div class="card-info">
                        <span class="category">Торт:</span>
                        <h2 class="title">Сметанковий</h2>
                    </div>
                </div>
                <div class="card-bottom">Калорії у порції 265 кКал</div>
            </article>
            <article class="card pastry cal-400">
                <div class="card-top">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1576618148400-f54bed99fcfd?w=500&q=80" alt="Тістечко Мафін">
                    </div>
                    <div class="card-info">
                        <span class="category">Тістечко:</span>
                        <h2 class="title">Мафін</h2>
                    </div>
                </div>
                <div class="card-bottom">Калорії у порції 305 кКал</div>
            </article>
            <article class="card cheesecake cal-500">
                <div class="card-top">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1528207776546-365bb710ee93?w=500&q=80" alt="Сирники Три ягоди">
                    </div>
                    <div class="card-info">
                        <span class="category">Сирники:</span>
                        <h2 class="title">Три ягоди</h2>
                    </div>
                </div>
                <div class="card-bottom">Калорії у порції 450 кКал</div>
            </article>
            <article class="card cake cal-600">
                <div class="card-top">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1565958011703-44f9829ba187?w=500&q=80" alt="Торт Смачний">
                    </div>
                    <div class="card-info">
                        <span class="category">Торт:</span>
                        <h2 class="title">Смачний</h2>
                    </div>
                </div>
                <div class="card-bottom">Калорії у порції 523 кКал</div>
            </article>
            <article class="card roll cal-400">
                <div class="card-top">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c?w=500&q=80" alt="Рулет Святковий">
                    </div>
                    <div class="card-info">
                        <span class="category">Рулет:</span>
                        <h2 class="title">Святковий</h2>
                    </div>
                </div>
                <div class="card-bottom">Калорії у порції 380 кКал</div>
            </article>
            <article class="card pie cal-300">
                <div class="card-top">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1519915028121-7d3463d20b13?w=500&q=80" alt="Пиріг Свято у бабусі">
                    </div>
                    <div class="card-info">
                        <span class="category">Пиріг:</span>
                        <h2 class="title">Свято у бабусі</h2>
                    </div>
                </div>
                <div class="card-bottom">Калорії у порції 298 кКал</div>
            </article>
            <article class="card cake cal-600">
                <div class="card-top">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1571115177098-24ec42ed204d?w=500&q=80" alt="Торт Ведмедик">
                    </div>
                    <div class="card-info">
                        <span class="category">Торт:</span>
                        <h2 class="title">Ведмедик</h2>
                    </div>
                </div>
                <div class="card-bottom">Калорії у порції 600 кКал</div>
            </article>
            <article class="card pastry cal-500">
                <div class="card-top">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1563729784474-d77dbb933a9e?w=500&q=80" alt="Тістечко Живі квіти">
                    </div>
                    <div class="card-info">
                        <span class="category">Тістечко:</span>
                        <h2 class="title">Живі квіти</h2>
                    </div>
                </div>
                <div class="card-bottom">Калорії у порції 438 кКал</div>
            </article>
            <article class="card pastry cal-400">
                <div class="card-top">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1519869325930-281384150729?w=500&q=80" alt="Тістечко Лимонне з маком">
                    </div>
                    <div class="card-info">
                        <span class="category">Тістечко:</span>
                        <h2 class="title">Лимонне з маком</h2>
                    </div>
                </div>
                <div class="card-bottom">Калорії у порції 348 кКал</div>
            </article>
        </main>
    </div>
    <footer class="footer">
        <div class="footer-contacts">
            <span class="contacts-label">Контакти:</span>
            <a href="mailto:tortik@smakota.ua" class="email-link">
                <span class="mail-icon">&#9993;</span>tortik@smakota.ua
            </a>
        </div>
        <div class="copyright">&copy; 2019 Smakota</div>
    </footer>
</body>
</html>
