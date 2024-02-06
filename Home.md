import { ComponentFixture, TestBed } from '@angular/core/testing';

import { SeloEdicaoComponent } from './selo-edicao.component';

describe('SeloEdicaoComponent', () => {
  let component: SeloEdicaoComponent;
  let fixture: ComponentFixture<SeloEdicaoComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ SeloEdicaoComponent ]
    })
    .compileComponents();

    fixture = TestBed.createComponent(SeloEdicaoComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
