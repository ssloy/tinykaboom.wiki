# KABOOM! in less than 200 lines of bare C++

**This is a software ray marching rendering. It is closely related to my  [software raytracer](https://github.com/ssloy/tinyraytracer/wiki). If you are looking for a software rasterizer, check the [other part of the lectures](https://github.com/ssloy/tinyrenderer/wiki).**

This article shows a trivial implementation of a ray marching, the goal is to go a little bit beyond simple spheres I rendered  in my <a href="https://github.com/ssloy/tinyraytracer/wiki">raytracer project</a>. I do not want to get photorealistic images, I want to have a *simple* stuff applicable to cartoons.

As always, we only have a bare compiler at our disposal, no third-party libraries are allowed. I don't want to bother with window managers, mouse/keyboard processing and so on. The result of our program will be a simple picture saved on the disk. I do not pursue speed/optimization at all, my goal is to show the basic principles.

So, how to draw such a picture in 180 lines of code under such restrictions?

<img src="https://raw.githubusercontent.com/ssloy/tinykaboom/master/out.jpg"/>

Here how an animation would look like:

<img src="https://github.com/ssloy/tinykaboom/raw/master/kaboom.gif"/>

А теперь разобьём всю задачу на несколько этапов:

<h1>Этап первый: прочитать предыдущую статью</h1>
Да, именно так. Самым первым делом нужно прочитать  <a href="https://habr.com/ru/post/436790/">предыдущую главу</a>, которая рассказывает об основах трассировки лучей. Она совсем короткая, в принципе, всякие отражения-преломления можно не читать, но хотя бы до рассеянного освещения дочитать всё же рекомендую. Код достаточно простой, народ его даже на микроконтроллерах запускает:

<img src="https://user-images.githubusercontent.com/1893754/51790311-aabe0600-2193-11e9-8a06-4f7101b1af59.gif"/>

<h1>Этап второй: рисуем одну сферу</h1>
Давайте нарисуем одну сферу, не заморачиваясь ни материалами, ни освещением. Для простоты эта сфера будет жить в центре координат. Примерно вот такую картинку я хочу получить:

<img src="https://raw.githubusercontent.com/ssloy/tinykaboom/c45987e9c4ad8594282e2af40775910b2b1c51ec/out.jpg"/>

Код смотреть <a href="https://github.com/ssloy/tinykaboom/tree/c45987e9c4ad8594282e2af40775910b2b1c51ec">здесь</a>, но давайте я приведу основной прямо в тексте статьи:

<source lang="cpp">
#define _USE_MATH_DEFINES
#include <cmath>
#include <algorithm>
#include <limits>
#include <iostream>
#include <fstream>
#include <vector>
#include "geometry.h"

const float sphere_radius   = 1.5;

float signed_distance(const Vec3f &p) {
    return p.norm() - sphere_radius;
}

bool sphere_trace(const Vec3f &orig, const Vec3f &dir, Vec3f &pos) {
    pos = orig;
    for (size_t i=0; i<128; i++) {
        float d = signed_distance(pos);
        if (d < 0) return true;
        pos = pos + dir*std::max(d*0.1f, .01f);
    }
    return false;
}

int main() {
    const int   width    = 640;
    const int   height   = 480;
    const float fov      = M_PI/3.;
    std::vector<Vec3f> framebuffer(width*height);

#pragma omp parallel for
    for (size_t j = 0; j<height; j++) { // actual rendering loop
        for (size_t i = 0; i<width; i++) {
            float dir_x =  (i + 0.5) -  width/2.;
            float dir_y = -(j + 0.5) + height/2.;    // this flips the image at the same time
            float dir_z = -height/(2.*tan(fov/2.));
            Vec3f hit;
            if (sphere_trace(Vec3f(0, 0, 3), Vec3f(dir_x, dir_y, dir_z).normalize(), hit)) { // the camera is placed to (0,0,3) and it looks along the -z axis
                framebuffer[i+j*width] = Vec3f(1, 1, 1);
            } else {
                framebuffer[i+j*width] = Vec3f(0.2, 0.7, 0.8); // background color
            }
        }
    }

    std::ofstream ofs("./out.ppm", std::ios::binary); // save the framebuffer to file
    ofs << "P6\n" << width << " " << height << "\n255\n";
    for (size_t i = 0; i < height*width; ++i) {
        for (size_t j = 0; j<3; j++) {
            ofs << (char)(std::max(0, std::min(255, static_cast<int>(255*framebuffer[i][j]))));
        }
    }
    ofs.close();

    return 0;
}
</source>

Класс векторов живёт в файле geometry.h, описывать я его здесь не буду: во-первых, там всё тривиально, простое манипулирование двух и трёхмерными векторами (сложение, вычитание, присваивание, умножение на скаляр, скалярное произвдение), а во-вторых, @gbg его уже <a href="https://habr.com/ru/post/248909/">подробно описал</a> в рамках курса лекций по компьютерной графике.

Картинку я сохраняю в <a href="https://en.wikipedia.org/wiki/Netpbm_format">формате ppm</a>; это самый простой способ сохранения изображений, хотя и не всегда самый удобный для дальнейшего просматривания.

Итак, в функции main() у меня два цикла: второй цикл просто сохраняет картинку на диск, а первый цикл - проходит по всем пикселям картинки, испускает луч из камеры через этот пиксель, и смотрит, не пересекается ли этот луч с нашей сферой. 

<b>Внимание, основная идея статьи:</b> если в прошлой статье мы аналитически считали пересечение луча и сферы, то сейчас я его считаю численно. Идея простая: сфера имеет уравнение вида x^2 + y^2 + z^2 - r^2 = 0 ; но вообще функция f(x,y,z) = x^2 + y^2 + z^2 - r^2 определена во всём пространстве. Внутри сферы функция f(x,y,z) будет иметь отрицательные значения, а снаружи сферы положительные. То есть, функция f(x,y,z) задаёт для точки (x,y,z) расстояние (со знаком!) до нашей сферы. Поэтому мы просто будем скользить вдоль луча до тех пор, пока либо нам не надоест, либо функция f(x,y,z) станет отрицательной. Функция sphere_trace() именно это и делает. 

<h1>Этап третий: примитивное освещение</h1>
Давайте закодим простейшее диффузуное освещение, вот такую картинку я хочу получить на выходе:

<img src="https://raw.githubusercontent.com/ssloy/tinykaboom/ef22c62142f293cc84a15cc4a6a64882ac1b2f6e/out.jpg"/>

Как и в прошлой статье, для простоты чтения я сделал один этап = один коммит. Изменения можно <a href="https://github.com/ssloy/tinykaboom/commit/ef22c62142f293cc84a15cc4a6a64882ac1b2f6e">смотреть тут</a>. 

Для диффузного освещения нам мало посчитать точку пересечения луча с поверхностью, нам нужно знать вектор нормали к поверхности в этой точке. Я этот нормальный вектор получил простыми <a href="https://en.wikipedia.org/wiki/Finite_difference">конечными разностями</a> по нашей функции расстояния до поверхности:

<source lang="cpp">
Vec3f distance_field_normal(const Vec3f &pos) {
    const float eps = 0.1;
    float d = signed_distance(pos);
    float nx = signed_distance(pos + Vec3f(eps, 0, 0)) - d;
    float ny = signed_distance(pos + Vec3f(0, eps, 0)) - d;
    float nz = signed_distance(pos + Vec3f(0, 0, eps)) - d;
    return Vec3f(nx, ny, nz).normalize();
}
</source>

В принципе, конечно, поскольку мы рисуем сферу, то нормаль можно получить гораздо проще, но я сделал так с заделом на будущее.

<h1>Этап четвёртый: давайте нарисуем паттерн на нашей сфере</h1>
А давайте нарисум какой-нибудь паттерн на нашей сфере, например, вот такой:

<img src="https://raw.githubusercontent.com/ssloy/tinykaboom/45ea36a1568ca8e1b2f44a1ea55a792709983ef9/out.jpg"/>

Для этого в предыдущем коде я изменил <a href="https://github.com/ssloy/tinykaboom/commit/45ea36a1568ca8e1b2f44a1ea55a792709983ef9">всего две строчки!</a>

Как я это сделал? Разумеется, у меня нет никаких текстур. Я просто взял функцию g(x,y,z) = sin(x) * sin(y) * sin(z) ; она опять же определена во всём пространстве. Когда мой луч пересекает сферу в какой-то точке, то значение функции g(x,y,z) в этой точке мне задаёт цвет пикселя.

Кстати, обратите внимание на концентрические круги по сфере - это артефакты моего численного подсчёта пересечения.

<h1>Этап пятый: displacement mapping</h1>
Для чего я захотел нарисовать этот паттерн? А он мне поможет нарисовать вот такого ёжика:
<img src="https://raw.githubusercontent.com/ssloy/tinykaboom/2c9e70fcee4f09fb563e5272f349763654b1eaad/out.jpg"/>

Там, где мой паттерн давал чёрный цвет, я хочу продавить ямку на нашей сфере, а где он был белым, там наоборот, вытянуть горбик.

Чтобы это сделать, достаточно <a href="https://github.com/ssloy/tinykaboom/commit/2c9e70fcee4f09fb563e5272f349763654b1eaad">изменить три строчки</a> в нашем коде:

<source lang="cpp">
float signed_distance(const Vec3f &p) {
    Vec3f s = Vec3f(p).normalize(sphere_radius);
    float displacement = sin(16*s.x)*sin(16*s.y)*sin(16*s.z)*noise_amplitude;
    return p.norm() - (sphere_radius + displacement);
}
</source>

То есть, я изменил расчёт расстояния до нашей поверхности, определив его как x^2+y^2+z^2 - r^2 - sin(x)*sin(y)*sin(z). По факту, мы определили <a href="https://en.wikipedia.org/wiki/Implicit_surface">неявную функцию</a>.

<h1>Этап шестой: очередная неявная функция</h1>
А почему это я оцениваю произведение синусов только для точек, лежащих на поверхности нашей сферы? Давайте переопределим нашу неявную функцию вот так:

<source lang="cpp">
float signed_distance(const Vec3f &p) {
    float displacement = sin(16*p.x)*sin(16*p.y)*sin(16*p.z)*noise_amplitude;
    return p.norm() - (sphere_radius + displacement);
}
</source>

Разница с предыдущим кодом совсем маленькая, лучше <a href="https://github.com/ssloy/tinykaboom/commit/ec1ed71b23bf398af1aade84e1a7a45afcbe57b5">посмотреть дифф</a>. Вот что получится в итоге:

<img src="https://raw.githubusercontent.com/ssloy/tinykaboom/ec1ed71b23bf398af1aade84e1a7a45afcbe57b5/out.jpg"/>

Таким образом мы можем определять несвязные компоненты в нашем объекте!

<h1>Этап седьмой: псевдослучайный шум</h1>
Предыдущая картинка уже начинает отдалённо напоминать взрыв, но произведение синусов имеет слишком регулярный паттерн. Нам бы какую-нибудь боолее "рваную", более "случайную" функцию... На помощь нам придёт <a href="https://en.wikipedia.org/wiki/Perlin_noise">шум Перлина</a>. Вот что-нибудь такое нам бы подошло гораздо лучше произведения синусов:

<img src="https://upload.wikimedia.org/wikipedia/en/e/e5/Perlin.png"/>

Как генерировать подобный шум - немного оффтоп, но вот основная идея: нужно сгенерировать случайных картинок с разными разрешениями, сгладить их, чтобы получить примерно такой набор:

<img src="https://cdn-images-1.medium.com/max/800/1*IKWYcJmsxKgLgJItPAvgXQ.png"/>

А потом просто их просуммировать:

<img src="https://library.creativecow.net/articles/zwar_chris/fractal_noise/3d_demo.jpg"/>

Подробнее прочитать можно <a href="https://medium.com/100-days-of-algorithms/day-88-perlin-noise-96d23158a44c">здесь</a> и <a href="https://library.creativecow.net/articles/zwar_chris/fractal_noise.php">здесь</a>.

Давайте <a href="https://github.com/ssloy/tinykaboom/commit/6ac4658d75cadaf095af7994572d79ceb395af9a">добавим немного кода</a>, генерирующего этот шум, и получим такую картинку:

<img src="https://raw.githubusercontent.com/ssloy/tinykaboom/6ac4658d75cadaf095af7994572d79ceb395af9a/out.jpg"/>

Обратите внимание, что в коде рендеринга я не изменил вообще ничего, изменилась только функция, которая "мнёт" нашу сферу.

<h1>Этап восьмой, финальный: добавляем цвет</h1>
Единственное, что я изменил в этом коммите, это вместо равномерного белого цвета я наложил цвет, который линейно зависит от величины приложенного шума:

<source lang="cpp">
Vec3f palette_fire(const float d) {
    const Vec3f   yellow(1.7, 1.3, 1.0); // note that the color is "hot", i.e. has components >1
    const Vec3f   orange(1.0, 0.6, 0.0);
    const Vec3f      red(1.0, 0.0, 0.0);
    const Vec3f darkgray(0.2, 0.2, 0.2);
    const Vec3f     gray(0.4, 0.4, 0.4);

    float x = std::max(0.f, std::min(1.f, d));
    if (x<.25f)
        return lerp(gray, darkgray, x*4.f);
    else if (x<.5f)
        return lerp(darkgray, red, x*4.f-1.f);
    else if (x<.75f)
        return lerp(red, orange, x*4.f-2.f);
    return lerp(orange, yellow, x*4.f-3.f);
}
</source>

Это простой линейный градиент между пятью ключевыми цветами. Ну а вот картинка!

<img src="https://raw.githubusercontent.com/ssloy/tinykaboom/master/out.jpg"/>

<h1>Заключение</h1>
Эта техника трассировки лучей называется ray marching. Домашнее задание простое: скрестить предыдущий рейтрейсер с блэкджеком и отражениями с нашим взрывом, да так, чтобы взрыв ещё и освещал всё вокруг!